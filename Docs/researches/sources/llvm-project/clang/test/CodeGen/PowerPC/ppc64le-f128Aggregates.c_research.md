# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-f128Aggregates.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-f128Aggregates.c`
Purpose: ppc64le ABI test for homogeneous `__float128` aggregates on PWR9 with `+float128`.

Important symbols/configuration: `func_f1`–`func_f9`, `func_fab`, `func_fabc`, `func_f2a2b`, plus caller checks.

Dependencies: `__float128`, `+float128`, target CPU `pwr9`.

Integration role: Extends homogeneous aggregate ABI coverage from `float` to IEEE quad FP.

Risks: Uses direct `[N x fp128]` returns up to 8 elements, then byval/sret at 9; any ABI rule change here would affect interoperable libraries.

Study notes: The caller checks show direct loads of aggregate arrays from globals, not scalar decomposition.
