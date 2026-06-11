# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage.cpp`
Primary end-to-end unsafe-buffer warning suite covering pointer arithmetic, array subscripts, raw arrays, members, lambdas/blocks, globals, typedefs, templates, pointer-to-member, multi-line declarations, and system-header suppression via self-include. `foo(...)` is the sink used to keep expressions alive, and `-fsafe-buffer-usage-suggestions` enables note text about `std::span`/`std::array` hardening. Main study value is breadth; explicit FIXME comments mark remaining gaps such as missing instantiation notes and file-scope access handling.
