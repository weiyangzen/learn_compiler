# Research: sources/llvm-project/clang/test/PCH/va_arg.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/va_arg.h`
Helper header defining `va_list` / `__ms_va_list` via builtins and two variadic helpers `f` and `h` that consume an `int` argument with `__builtin_va_arg`. It is the semantic payload for both C and C++ varargs PCH tests. Integration role is builtin-type and expression serialization.
