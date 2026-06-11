# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-f128-builtins.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-f128-builtins.c`
Purpose: Verifies builtin libc/libm entrypoint rewriting for PowerPC64 long-double mode differences.

Important symbols/configuration: `test_printf`, `test_vsnprintf`, `test_scanf`, `test_nexttoward`, etc. Runs compare default IBM long double (`PPC128`) with `-mabi=ieeelongdouble` (`IEEE128`).

Dependencies: Builtin function lowering, libc symbol naming conventions like `__printfieee128`, `__snprintfieee128`, `__nexttowardieee128`.

Integration role: Ensures Clang chooses the ABI-correct runtime symbol when `long double` changes representation.

Risks: Symbol spelling is platform/GLIBC-specific. The test is about front-end call target selection, not library availability.

Study notes: `nexttowardl` is called out separately because glibc gives it special treatment compared with stdio-family renaming.
