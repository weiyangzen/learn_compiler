# Research: sources/llvm-project/clang/test/SemaCXX/cxx1z-init-statement-template.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-init-statement-template.cpp`
Purpose: minimal positive test that `if`/`switch` init-statements work inside templates. Important symbols are `Buffer<N>`, `parse`, and the two templated functions using `A a = parse(buffer)` in the init slot. Integration role is smoke coverage for templated parsing/sema of C++17 init-statements; low risk but useful as a parser/regression sentinel.
