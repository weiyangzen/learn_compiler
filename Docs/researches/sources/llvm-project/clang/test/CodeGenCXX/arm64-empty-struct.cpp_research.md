# Research: sources/llvm-project/clang/test/CodeGenCXX/arm64-empty-struct.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/arm64-empty-struct.cpp`
- Purpose: arm64 DarwinPCS varargs regression for empty structs.
- Key points: `__builtin_va_arg(l, Empty)` must not generate GEP/load of a real object, while `int` extraction still uses normal `va_arg`. Study note: same safety concern as the ARM test, but for the Darwin arm64 varargs ABI.
