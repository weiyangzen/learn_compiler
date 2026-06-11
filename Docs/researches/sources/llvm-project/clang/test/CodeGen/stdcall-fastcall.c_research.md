# Research: sources/llvm-project/clang/test/CodeGen/stdcall-fastcall.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/stdcall-fastcall.c`
Purpose: extensive i386 calling-convention ABI test for `fastcall`, `stdcall`, and `thiscall`. `f4`–`f6`, function-pointer globals `pf1`–`pf6`, K&R-style `f7`, many `bar*` wrappers, and `foo14` (fastcall sret return) collectively verify callconv names, `inreg`, `byval`, and sret placement. Risk is ABI drift in argument expansion/coercion or call-site convention tagging.
