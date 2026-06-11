# Research: sources/llvm-project/clang/test/AST/ByteCode/ms.cpp

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/ms.cpp`
- Purpose: tiny MS-extension regression test for bytecode constant evaluation with `-fms-extensions` and exceptions enabled. It checks `_rotl`, `__unaligned`, and `__noop`.
- Important symbols are the builtin expressions themselves and `noopIsActuallyNoop()`, which proves `__noop` suppresses evaluation and side effects. Integration role is platform-extension smoke coverage; risk is mostly target/extension support drift rather than core interpreter logic.
