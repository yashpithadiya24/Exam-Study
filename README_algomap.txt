AlgoMap Study Desk — completed coding-logic update

OPEN
- Open algomap_study_dashboard.html directly in a modern browser.
- Or extract algomap_study_dashboard.zip and open index.html.

PROBLEM COVERAGE
- 166 listed problem entries from the three supplied PDFs.
- 158 distinct problem keys/solution types; repeated entries reuse the same solution fragment.
- Each distinct problem has a C, C++, and Java code variant (498 language variants across the 166 displayed entries).
- The code panel shows the essential function/method fragment, not a complete main method or input/output program.
- Fragments are multiline, indented, and written in language-appropriate syntax. C and C++ naturally share syntax for many primitive-array algorithms; Java uses Java method, array, boolean, and class syntax.

CODING CONSTRAINTS
- C/C++ use primitive arrays, manual algorithms, and explicit linked-list/tree structures where needed; no STL sorting or container shortcuts are used.
- Java avoids convenience collections and forbidden String APIs. String operations are limited to length() and charAt(); many mutable text algorithms use char arrays.
- Some tree/list fragments require a Node/TreeNode definition or a small allocation helper. These are function fragments, so connect the shown method to the matching node definition and caller-owned buffers.
- Output buffers and fixed-size working arrays must be sized for the actual input limits.

VISUAL WALKTHROUGHS
- All 113 Medium, Hard, and Very Hard entries show a non-empty step-through visual.
- Easy entries do not show the visual panel.
- The walkthrough uses topic-specific visualizations (arrays, stacks, windows, graphs, linked lists, matrices, bits, DP, patterns, and more), with a safe generic visual fallback.

VALIDATION PERFORMED
- Dashboard JavaScript passed `node --check`.
- All 158 C fragments passed C11 syntax compilation with minimal helper/type stubs.
- All 158 C++ fragments passed C++17 syntax compilation with minimal helper/type stubs.
- All 158 Java fragments passed `javac` compilation with common helper/type stubs.
- Representative runtime checks passed for array reversal, electricity-bill slabs, exam seating, total subarray strength, special-character-preserving letter reversal, and base conversion.
- These are syntax checks plus representative runtime checks, not exhaustive unit tests for every input edge case.

SOURCE NOTES / LIMITATIONS
- The PDFs contain a conflict in the Dominant Number example: the listed example does not satisfy the stated strict greater-than-frequency rule. The dashboard preserves the stated rule and flags the conflict.
- The Time class wording says subtraction starts from the initial time, while the sample subtracts from the time after addition. The ambiguity is flagged.
- Sentence-ranking tie-breaking and punctuation/tokenization rules are not fully specified; the implementation scores space-separated words and preserves input order on ties.
- Target Sum uses a fixed DP sum range of +/-10000; enlarge the buffer/offset for larger input totals.
- The LRU fragment uses manual arrays and a doubly linked list. To obey the no-built-in-map restriction, key lookup is linear O(capacity); O(1) average lookup requires adding a custom hash table.

PROGRESS
- Solved status is stored locally in the browser using localStorage. It does not sync across browsers/devices.
