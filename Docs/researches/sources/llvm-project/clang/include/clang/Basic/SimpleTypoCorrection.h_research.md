# Research: sources/llvm-project/clang/include/clang/Basic/SimpleTypoCorrection.h

Source group: `group-004793-913962f75d3c`
Grouped report: `Docs/researches/groups/group-004793-913962f75d3c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/SimpleTypoCorrection.h`
- Purpose: lightweight typo-correction helper using edit-distance ranking. It tracks the best candidate string and index across `add(...)` calls and exposes `getCorrection`, `hasCorrection`, and `getCorrectionIndex`.
- Dependencies/integration/risk: depends only on `StringRef` plus forward-declared `IdentifierInfo`, so it is designed for cheap use in parsing/sema suggestion paths. Risk is heuristic simplicity: `MaxEditDistance` is derived only from typo length, so behavior is intentionally basic and may reject useful corrections or prefer earlier candidates via `BestIndex`/`NextIndex`.
