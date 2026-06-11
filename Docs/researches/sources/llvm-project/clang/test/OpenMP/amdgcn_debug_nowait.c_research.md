# Research: sources/llvm-project/clang/test/OpenMP/amdgcn_debug_nowait.c

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/amdgcn_debug_nowait.c`
Purpose: minimal compile-only regression for an AMDGCN `target data` containing `target nowait` under line-table debug info. Important symbols are just `test()` and mapped variable `c`; there are no FileCheck assertions. Dependencies are host/device OpenMP offload compilation and debug-info generation. Risk/study note: this is a “do not crash / do not miscompile debug path” test.
