# Research: sources/llvm-project/clang/test/Sema/riscv-bad-intrinsic-pragma.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-bad-intrinsic-pragma.c`
Warning-only parser test for `#pragma clang riscv intrinsic ...`. It rejects unknown forms, wrong first tokens, and extra trailing tokens, then `FileCheck`s that no spurious warnings remain. This is about pragma spelling validation, not intrinsic semantics.
