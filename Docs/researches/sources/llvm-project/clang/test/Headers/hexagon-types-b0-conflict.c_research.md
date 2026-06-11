# Research: sources/llvm-project/clang/test/Headers/hexagon-types-b0-conflict.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/hexagon-types-b0-conflict.c`
- Purpose: Regression for macro hygiene around `B0` when including `hexagon_types.h`.
- Notes: The test simulates the POSIX `termios.h` macro, verifies `B0` is restored after include, and in C++ checks the lowercase `b0()` vector accessor alias still works; this is a header-robustness test against macro collisions.
