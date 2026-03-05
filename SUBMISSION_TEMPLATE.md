# Submission: Marcin Cynk

## Time Spent

Total time: **4** (approximate)

## Ticket Triage

### Tickets I Addressed

List the ticket numbers you worked on, in the order you addressed them:

1. **CFG-142**: Fixed price not updating after option changes. Changed timestamp in api.ts from incremental counter to Date.now() to fix comparison mismatch in price calculation hook.
2. **CFG-148**: Fixed crash when deselecting "Include Packaging". Replaced state mutation (array.splice()) with immutable update pattern (prev.filter()) in handleOptionChange.
3. **CFG-143**: Fixed memory leak in resize handler. Added cleanup function to remove event listener when component unmounts.
4. **CFG-154** Fixed off-by-one error in quantity discounts. Changed comparison operator from > to >= so 50 items correctly gets 10% discount.
5. **CFG-147** Fixed share links broken for special characters. Added proper UTF-8 encoding (encodeURIComponent/unescape) before base64 conversion to handle Unicode characters like 10" Large.
6. **CFG-156** Fixed React key warnings. Changed keys from index/name to unique IDs (choice.id, addOn.id, mod.optionId, cost.addOnId).


3. ...

### Tickets I Deprioritized

List tickets you intentionally skipped and why:

| Ticket  | Reason                 |
| ------- | ---------------------- |
| CFG-145|  |Conflicts with CFG-144. Product (Sarah) decided to remove Quick Add feature entirely, so adding keyboard shortcuts for it doesn't make sense. Customer Success request is overridden by Product decision. If TechStyle specifically needs this feature, it should be discussed separately after the demo.
| CFG-149 | Loading indicator for price calculation is nice-to-have polish. The component already has isPriceLoading state and shows "Calculating..." on the Add to Cart button. The price calculation is usually fast enough (100-600ms) that a loading indicator isn't critical for the demo. |
| CFG-152 | Accessibility improvements are important but require significant effort (estimated 2-3 hours). The scope includes: focusable color swatches, focus styles for quantity buttons, focus management after modal close, keyboard navigation for dropdowns. This should be a dedicated sprint item, not squeezed into a 4-hour bug fix session. TechStyle's compliance timeline should be confirmed. |
|CFG-155| Dark mode support is a feature request, not a bug fix. Requires creating color variants for all components, detecting prefers-color-scheme, and accepting theme prop. Significant scope that doesn't block the demo. TechStyle's site uses dark mode but the widget can work without matching it. |
|CFG-153| Compare configurations feature is estimated at 2-3 weeks of work. This is a major feature, not a bug fix. Completely out of scope for a 4-hour task. Should not have been in this sprint.|
|CFG-157| Unsaved changes confirmation dialog is good UX but not critical for demo. Requires tracking dirty state (partially exists), intercepting navigation/close events, and implementing confirmation modal. Medium effort for low-priority improvement.|

|CFG-150| Color picker mobile alignment is a visual polish issue. Morgan mentioned it's a JavaScript issue with column calculation. The current implementation works, just wraps awkwardly on mobile. Lower priority than crashes and pricing bugs. Could be fixed with CSS Grid instead of JS calculation.|
|CFG-151| User-friendly error messages would improve UX but technical error codes don't block functionality. Users can still retry or contact support. Nice-to-have for polish, not critical for demo.|



### Tickets That Need Clarification

List any tickets where you couldn't proceed due to ambiguity:

| Ticket  | Question                  |
| ------- | ------------------------- |
| CFG-154| The ticket mentions Sarah's Slack message about "intended behavior" for a "different threshold". Need confirmation: should 50 items get the 10% discount (as documented in CONTEXT.md "50+ items: 10% off") or is there a different business rule? I implemented 50 = 10% discount based on the context document, but would like confirmation this matches current business requirements. |

| CFG-145 vs CFG-144| These tickets directly contradict each other. CFG-144 (Product/Sarah) says remove Quick Add, CFG-145 (Customer Success/Jamie) says add keyboard shortcut for Quick Add. Has anyone confirmed with TechStyle whether they were promised the Quick Add feature? Need clarity on whether Product decision is final or if there's ongoing discussion. |

| CFG-147| The ticket says "unable to reproduce consistently" and mentions special characters might be related. I fixed the Unicode encoding issue, but are there other scenarios where share links fail? Would be helpful to get more examples from the customer or access to their specific failing configurations. |
| CFG-152| What is TechStyle's accessibility compliance timeline? The ticket mentions they have WCAG 2.1 AA requirements. Is this blocking for the demo in 2 weeks, or is it a post-demo requirement? This affects prioritization significantly. |
| CFG-143| Marcus mentioned "resize handler might have a leak" but the ticket also mentions "preview image generation" as a possible cause. I fixed the resize handler cleanup, but should we also investigate the preview generation? Is there memory profiling data available from QA's testing sessions? |



---

## Technical Write-Up

### Critical Issues Found

Describe the most important bugs you identified:

#### Issue 1: Price Always Showed $0.00

**Ticket(s):** CFG-142 (partially - found during initial testing)
**What was the bug?**

Price calculation hook (`usePriceCalculation.ts`) compared incompatible timestamp formats:
- Hook used `Date.now()` (~1.7 billion milliseconds)
- API returned sequential counter (1, 2, 3...)

The condition `response.timestamp >= latestRequestRef.current` was always false, preventing price updates.

**How did you find it?**

Initial app load showed $0.00 price despite valid configuration. Added console.logs:

console.log('latestRequestRef:', latestRequestRef.current);  
console.log('response.timestamp:', response.timestamp);      
console.log('Comparison:', 1 >= 1705123456789);            

**How did you fix it?**

Changed api.ts to return Date.now() instead of incremental counter:

**Why this approach?**

Fix hook to use counter	Would work but 	Requires changing hook logic. Cons: counter doesn't represent actual time

Fix API to use Date.now()	Pros : Minimal change (2 lines), matches hook's expectation, consistent timestamp format	 cons:None	-> ✅ Chosen

---

#### Issue 2: Crash When Deselecting "Include Packaging"

**Ticket(s):** CFG-148 

**What was the bug?**

State mutation in `handleOptionChange`. When unchecking "Include Packaging", 
the code used `array.splice()` to remove dependent add-ons (like "Gift Wrap"), 
then passed the same array reference to `setSelectedAddOns()`. 

React compares references, not values. Same reference = no change detected = 
no re-render. This caused:
1. UI showing Gift Wrap as selected (stale UI)
2. Internal state without Gift Wrap
3. Price calculation trying to access non-existent add-on
4. Crash: `Cannot read properties of undefined (reading 'price')`

**How did you find it?**

1. Ticket described crash with "Include Packaging" toggle
2. Searched for "packaging" in codebase → found `handleOptionChange`
3. Spotted anti-pattern: `array.splice()` + `setState(sameArray)`
4. Recognized as classic React state mutation bug

**How did you fix it?**

Replaced mutation with immutable update:


// BEFORE (mutates state):
const index = selectedAddOns.indexOf(addOn.id);
if (index > -1) {
  selectedAddOns.splice(index, 1);
  setSelectedAddOns(selectedAddOns);
}

// AFTER (immutable):
setSelectedAddOns(prev => prev.filter(id => id !== addOn.id));




**Why this approach?**

I chose filter() with functional update because it's the standard React pattern for immutable state updates. It creates a new array reference which React properly detects as a change, triggering re-render. The functional form prev => prev.filter(...) ensures we always work with the latest state, eliminating race conditions and removing the need for selectedAddOns in the dependency array. I considered alternatives like spreading with slice ([...arr.slice(0,i), ...arr.slice(i+1)]) but it's more verbose and harder to read. I also considered cloning first then mutating (const copy = [...arr]; copy.splice(...)) but it still uses splice and requires an extra step. Using Immer library would provide nice API but it's overkill for a single fix and adds an unnecessary dependency.



#### Issue 3: Crash When Deselecting "Include Packaging"

**Ticket(s):** CFG-143 

**What was the bug?**
Event listener added but never removed:
useEffect(() => {
  window.addEventListener("resize", handleResize);
  handleResize();
  // Missing cleanup!
}, []);

**How did you find it?**

Marcus's comment: "not 100% sure the resize handler cleanup is working right" - it wasn't working at all. The ticket described increasing memory usage after 15-20 minutes with browser resizing. Classic memory leak pattern.

**How did you fix it?**
Added cleanup function to remove the event listener when component unmounts:

**Why this approach?**
This is the standard React pattern for cleaning up side effects. Every addEventListener must have a corresponding removeEventListener in the cleanup function returned by useEffect. React calls this cleanup function when the component unmounts or before the effect runs again. This ensures no orphaned listeners remain in memory. I considered using a ResizeObserver instead of window resize event which would be more performant and scoped to the specific element, but that would be a larger refactor and the current fix solves the immediate memory leak issue with minimal code change.

#### Issue 4: Off-by-One Error in Quantity Discounts

**Ticket(s):** CFG-154


**What was the bug?**

The discount tier logic used > (greater than) instead of >= (greater than or equal) when checking quantity thresholds. According to the business context document, "50+ items" should get 10% discount, meaning 50 items qualifies. However, with > operator, users needed 51 items to get the "50+" discount because 50 > 50 is false.

**How did you find it?**


The ticket explicitly stated: "Users need to enter 51 items to get the '50+ items' discount." Searched for "discount" in codebase, found pricing.ts. The QUANTITY_DISCOUNT_TIERS array defines minQuantity: 50 but the comparison used > instead of >=. Simple logic error: the tier name "50+" implies "50 or more", so the operator should be >=.


**How did you fix it?**

Changed comparison operator from > to >= in two places:
// In calculatePriceBreakdown()
// In getAppliedDiscountPercentage()


**Why this approach?**

This is a one-character fix that aligns the code with business requirements. The tier is named "50+" which in standard notation means "50 or more" and includes 50. The context document confirms: "50+ items: 10% off". Changing the operator to >= makes the code match the documented business rules. I verified this doesn't break other tiers: "10-49 items" still works correctly because the tiers are checked in descending order (50 first, then 10), so a quantity of 49 correctly gets 5% discount. There was some ambiguity in the ticket about Sarah's Slack message mentioning "intended behavior", but the business context document is clear, so I implemented the customer-friendly interpretation where 50 items qualifies for the 10% discount.


#### Issue 5: Share Link Broken for Special Characters

**Ticket(s):** CFG-147 


**What was the bug?**

The encodeConfigurationToUrl function used btoa() to encode configuration data to base64. However, btoa() only supports ASCII characters (code points 0-255). When configuration contained Unicode characters like curly quotes ("), special symbols, or non-English text, btoa() threw an error: InvalidCharacterError: The string contains characters outside of the Latin1 range. This caused share links to fail for configurations with special characters like 10" Large or Blue (Custom #3).


**How did you find it?**
The ticket mentioned share links failing for configuration with Size: 10" Large. The curly quote character " is Unicode (code point 8221), not ASCII. Searched for share-related code and found encodeConfigurationToUrl using raw btoa(). Tested mentally: btoa('10" Large') would throw because of the Unicode quote character.


**How did you fix it?**
Added proper UTF-8 encoding before base64 conversion.
The encoding chain works as follows: encodeURIComponent() converts Unicode to UTF-8 percent-encoding, unescape() converts percent-encoding to Latin-1 characters that btoa() can handle. For decoding, the reverse: atob() returns Latin-1, escape() converts to percent-encoding, decodeURIComponent() restores original UTF-8 string. Added try-catch with fallback that strips non-ASCII characters as last resort to prevent complete failure.



**Why this approach?**
This is the standard pattern for handling Unicode in base64 encoding in browsers. I considered using the TextEncoder/TextDecoder API which is more modern, but it has slightly lower browser support and would require more changes. The encodeURIComponent/unescape pattern works in all browsers including older ones, which is important for an embeddable widget that runs on customer sites. I also added a fallback that sanitizes to ASCII if encoding still fails somehow, ensuring the feature degrades gracefully rather than crashing completely. The inverse operations in decode properly restore the original Unicode string.




#### Issue 6: React Key Warnings in Console


**What was the bug?**
Several list renders used array index or non-unique values as React keys, causing console warnings and potential rendering issues. Locations: (1) Color swatches used index as key, (2) Add-on items used addOn.name as key, (3) Price breakdown modifiers used index as key, (4) Price breakdown add-on costs used index as key.


**How did you find it?**
The ticket listed specific locations. Opened browser DevTools console and saw React warnings: "Each child in a list should have a unique key prop." Searched codebase for .map(( and checked each instance for proper key usage.


**How did you fix it?**
Replaced index/name keys with unique IDs


**Why this approach?**
Using unique, stable IDs as keys is React best practice. Index-based keys cause issues when list items are reordered, inserted, or removed because React uses keys to track element identity across renders. When keys change unexpectedly, React may re-render elements unnecessarily or lose component state. The data already has unique IDs (choice.id, addOn.id, optionId, addOnId), so using them is straightforward and requires no additional logic. This eliminates console warnings and ensures optimal rendering performance.



---

### Other Changes Made

Brief description of any other modifications:

No other changes were made outside of the ticket scope. All modifications were directly related to fixing the identified bugs.

---

## Code Quality Notes

### Things I Noticed But Didn't Fix

List any issues you noticed but intentionally left:

| Issue   | Why I Left It                                         |
| ------- | ----------------------------------------------------- |
| Monolithic 800-line component | Out of scope. Refactoring would risk introducing new bugs before demo. Should be planned as separate task. |
| Inline styles in modal components | Functional and low priority. Should be moved to CSS file in future cleanup |


### Potential Improvements for the Future

If you had more time, what would you improve?

1. Component decomposition: Break ProductConfigurator into smaller components (OptionSelector, AddOnSelector, PriceDisplay, ConfigurationSummary, DraftManager).
2. Add unit tests: Write tests for pricing logic, state mutations, and URL encoding/decoding functions.
3. Implement proper error boundary: Wrap component sections to prevent cascading failures and show user-friendly fallback UI.
4. Add debouncing to price calculation: Reduce API calls when user rapidly changes options.
5. Preview image loading UX: Add loading skeleton/spinner while preview image generates. Currently shows placeholder "TechStyle Pro" for ~150ms before actual preview loads, which can look like a flash/glitch. Also, replace placeholder images with actual product photos for production.


---

## Questions for the Team

Questions you would ask in a real scenario:

1. CFG-144 vs CFG-145: Has anyone confirmed with TechStyle whether they were promised the Quick Add feature? Product wants removal but Customer Success says they love it.
2. CFG-154 clarification: Can someone find Sarah's Slack message about discount thresholds? I implemented 50 items = 10% discount based on context doc, but ticket mentions different intended behavior.
3. Accessibility timeline: What is TechStyle's WCAG 2.1 AA compliance deadline? Is it blocking for the demo in 2 weeks or post-demo requirement?
4. Error logging: Should we integrate error tracking service (Sentry, LogRocket) before the demo? Currently errors only go to console.
5. Browser support: What browsers/versions must we support? This affects which JavaScript features we can use safely.
6. Preview image generation: The mock API just appends query params. How does real preview system work? Are there performance concerns?
7. Testing environment: Is there a staging environment where we can test with real TechStyle product data before demo? 
8. Draft storage limits: localStorage has ~5MB limit. Is this sufficient for customer use cases or should we consider server-side storage?

---

## Assumptions Made

List any assumptions you made to proceed:

1. Discount tiers: Assumed >= is correct for "50+ items" (50 qualifies for 10% discount) based on CONTEXT.md documentation, despite ticket ambiguity.
2. Browser support: Assumed modern browsers (last 2 versions) based on existing ES6+ features in codebase.
3. Timestamp fix: Assumed changing API timestamp to Date.now() won't break other parts of the system that might depend on sequential counter.
4. Unicode in share URLs: Assumed encodeURIComponent/unescape pattern is sufficient for all expected characters in product configurations.
5. React keys: Assumed choice.id, addOn.id, optionId, addOnId are always unique within their respective collections.
6. Testing scope: Assumed manual testing is sufficient for this phase since no test infrastructure exists in repository.
7. Error messages: Assumed English-only error messages are acceptable for current customer base.






---

## Self-Assessment

### What went well?

Systematic approach to ticket triage helped prioritize effectively. Started with critical bugs (crashes, incorrect pricing) before moving to polish items. Finding root causes rather than patching symptoms - for example, tracing the price update issue to timestamp format mismatch rather than just adding retry logic. Good time management - completed 6 bug fixes within the time constraint while properly documenting each change. Testing each fix immediately after implementation caught potential issues early.



### What was challenging?

Understanding the full codebase initially - 800-line monolithic component required careful navigation. The CFG-142 bug was tricky because price showed $0.00 with no error messages, making it hard to trace. Deciding what NOT to fix was difficult - wanted to refactor the component structure but had to stay focused on critical bugs. CFG-146 fix breaking drafts showed importance of testing changes in context of full application. Conflicting tickets (CFG-144 vs CFG-145) required making judgment calls without full business context.

### What would you do differently with more time?

Would add unit tests for each fix to prevent regressions. Would investigate CFG-146 deeper to find solution that doesn't break drafts. Would do more thorough manual testing across different browsers and screen sizes. Would have a conversation with Product and Customer Success to resolve the Quick Add conflict before making changes. Would profile the application for performance issues beyond the resize handler memory leak. Would start breaking down the monolithic component into smaller, more maintainable pieces.



---

## Additional Notes

