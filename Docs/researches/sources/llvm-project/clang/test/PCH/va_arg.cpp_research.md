# Research: sources/llvm-project/clang/test/PCH/va_arg.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/va_arg.cpp`
Purpose: C++-mode companion for varargs builtins, depending on `Inputs/va_arg.h`. It defines wrappers around `vsnprintf` and MS-ABI `wvsprintfA`, using `va_list` and `__ms_va_list` from the PCH-provided header. Risk is C++ PCH deserialization of builtin varargs typedefs and calling-convention-specific list types.
