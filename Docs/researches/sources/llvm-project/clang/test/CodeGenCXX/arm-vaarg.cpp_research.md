# Research: sources/llvm-project/clang/test/CodeGenCXX/arm-vaarg.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/arm-vaarg.cpp`
- Purpose: Verifies variadic extraction of empty structs on ARM does not dereference or load invalid storage.
- Key points: `take_args` performs `__builtin_va_arg(l, Empty)` and then `__builtin_va_arg(l, int)`; checks forbid loads of `%struct.Empty` while still requiring normal integer extraction. Study note: this is about safe lowering of zero-sized/empty C++ types in varargs.
