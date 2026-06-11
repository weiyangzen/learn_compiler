# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma-misuse.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-pragma-misuse.cpp`
Negative parser/semantic tests for pragma misuse: nested `begin`, unmatched `end`, invalid option names, and an unclosed region at end of file. It includes `warn-unsafe-buffer-usage-pragma.h` to verify include-boundary behavior. Integration role is robust diagnostic handling for pragma state.
