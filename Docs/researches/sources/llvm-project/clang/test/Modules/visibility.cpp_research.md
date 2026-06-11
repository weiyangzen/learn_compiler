# Research: sources/llvm-project/clang/test/Modules/visibility.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/visibility.cpp`
- Purpose: validates that PCM reuse is independent of the visibility mode used to build the module, and that TU visibility still controls emitted symbols.
- Important symbols/configuration: builds `foo` twice with `-fvisibility=default` and `hidden`, then compiles `test.cpp` in both modes against either PCM; functions `f1`, `f2`, `f3`, `f4`, and `test` drive the IR checks.
- Dependencies/integration: split-file defines `foo.h`, `test.cpp`, and `foo.modulemap`; requires `arm64e-apple-macos`.
- Risks/study notes: ABI-centric test; expected IR differentiates external, internal, and `linkonce_odr` visibility and proves the module file itself is shareable across TU visibility modes.
