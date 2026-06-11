# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-cache.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-cache.c`
Purpose: Smoke test that `__builtin_dcbf` accepts addresses of multiple scalar and array element types and always lowers to `@llvm.ppc.dcbf(ptr ...)`.

Important symbols/configuration: Globals `A`/`B`/`C`/`D`/`E`/`F` and matching local parameters cover `int`, `float`, and `double`, both scalar and array element addressing. The test uses one Linux triple and only checks for intrinsic presence, not full IR structure.

Dependencies: Depends on builtin address acceptance in the frontend and PowerPC backend emission of the cache-management intrinsic.

Integration role: This file protects the type-generic surface of the cache-flush builtin. It confirms the builtin operates on addresses regardless of pointee type, which is relevant because the intrinsic itself is typeless aside from `ptr`.

Risks: It does not verify alignment, volatility, or whether different source expressions produce the correct address arithmetic; the `CHECK` lines only assert intrinsic calls exist.

Study notes: This is a minimal coverage test. The main takeaway is that builtin selection ignores pointee element type and normalizes everything to a pointer argument in IR.
