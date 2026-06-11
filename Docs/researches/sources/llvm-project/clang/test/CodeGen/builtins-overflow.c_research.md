# Research: sources/llvm-project/clang/test/CodeGen/builtins-overflow.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-overflow.c`
- Purpose: validates lowering of generic and typed overflow-checking builtins for add/sub/mul, including mixed signedness and `_BitInt` cases.
- Important setup: run on i686, x86_64, and mingw x86_64 with `LONG_TYPE`/`LONG_MAX` check substitutions to account for ABI differences.
- Important symbols: many `test_*overflow*` functions check `__builtin_*_overflow` and typed variants (`uadd`, `sadd`, etc.). The checks cover direct lowering to `llvm.{s,u}{add,sub,mul}.with.overflow.*`, truncation/extension when the destination type differs, and extra overflow tests for mixed-sign or narrowed results.
- Dependencies/integration: depends on LLVM overflow intrinsics plus Clang’s higher-level overflow semantics when operand/result widths or signedness do not match exactly.
- Risks/study notes: the mixed-sign multiplication cases are the most instructive and subtle; Clang sometimes rewrites through unsigned multiply on absolute values and synthesizes extra range/underflow checks. `_BitInt(31/127/128)` coverage shows that arbitrary-width integers should map directly to matching-width overflow intrinsics.
