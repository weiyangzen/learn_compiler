# Research: sources/llvm-project/llvm/lib/Analysis/CmpInstAnalysis.cpp

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/CmpInstAnalysis.cpp`
- Purpose: helper routines for folding/analyzing compare instructions, especially mapping predicates to compact codes and decomposing compares into masked bit tests.
- Important symbols/config:
  - `getICmpCode`, `getPredForICmpCode`, `predicatesFoldable`.
  - `getPredForFCmpCode`.
  - `decomposeBitTestICmp` and `decomposeBitTest`: convert compares such as `<`, `==`, `!=`, truncation-based tests, and masked-and patterns into `DecomposedBitTest {X, Mask, C, Pred}`.
- Dependencies: IR compare instructions, constants/APInt, `PatternMatch`.
- Integration role: utility layer likely used by folds/transforms that reason about compares in canonical bit-test form.
- Risks:
  - Decomposition is intentionally pattern-limited; many cases return `std::nullopt`.
  - Signed/unsigned and strict/non-strict predicate normalization is subtle.
  - Pointer compares are excluded in `decomposeBitTest`.
- Study notes: the useful mental model is “recognize compare-as-mask-test”; the code first canonicalizes predicates, then matches powers-of-two / negated-powers-of-two / `and` / `trunc` forms.
