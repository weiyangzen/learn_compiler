# Research: sources/llvm-project/llvm/lib/Support/KnownBits.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/KnownBits.cpp`
- Purpose/integration: dense transfer functions for LLVM’s known-zero/known-one bit reasoning, central to optimizer/value-tracking logic.
- Key symbols/deps/risks/study notes: this file implements arithmetic/logical/shift/saturating/compare reasoning over `KnownBits`, including helpers like `computeForAddCarry`, `computeForAddSub`, `mul`, `div/rem`, `shl/lshr/ashr`, `abs`, `umax/smax`, saturating truncations, `avg*`, `clmul`, and printers. It relies heavily on `APInt` extremal-value reasoning and often returns all-zero knowledge instead of “conflict” when all executions would be poison; the main study risk is semantic coupling to LLVM IR flags (`nsw`, `nuw`, `exact`, poison on bad shift/divide), so small logic changes can silently miscompile optimizations.
