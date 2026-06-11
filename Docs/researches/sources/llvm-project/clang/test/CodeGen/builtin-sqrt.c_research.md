# Research: sources/llvm-project/clang/test/CodeGen/builtin-sqrt.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-sqrt.c`
Two-mode test for `__builtin_sqrtf` on Darwin, split by `-fmath-errno`. It checks the front end chooses libc `sqrtf` when errno semantics matter and `llvm.sqrt.f32` with `memory(none)` when they do not, which is a classic builtin-vs-library lowering boundary.
