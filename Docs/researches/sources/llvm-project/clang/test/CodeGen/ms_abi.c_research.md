# Research: sources/llvm-project/clang/test/CodeGen/ms_abi.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_abi.c`
Purpose: tests `ms_abi`/`sysv_abi` interop on x86_64 plus Win64 varargs and struct passing. `f1`/`f2`/`f3` verify callconv selection, `f4`-`f6` verify `__builtin_ms_va_*` behavior, and `f7` checks Win64-style by-pointer passing/return for `struct i128`. Integration role is ABI attribute lowering and va_list support; risk is call-site mismatch or wrong sret/byval handling.
