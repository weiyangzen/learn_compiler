# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-varargs-f128.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-varargs-f128.c`
Purpose: Tests varargs extraction of `__float128`, `long double`, and `struct{long double}` on ppc64le, including OpenMP host/device mismatch scenarios.

Important symbols/configuration: `omp`, `f128`, `long_double`, `long_double_struct`; `OMP-TARGET` vs `OMP-HOST`, `IEEE` vs `IBM` check prefixes. `ldbl128_s` wraps a long double.

Dependencies: `<stdarg.h>`, `+float128`, `-mabi=ieeelongdouble`, OpenMP offloading host IR file plumbing, `llvm.ptrmask`, `llvm.memcpy`.

Integration role: Ensures vararg extraction honors the active long-double ABI and that target-device code can differ from host code when offloading.

Risks: High ABI complexity: same source must lower differently for IBM `ppc_fp128` and IEEE `fp128`, and differently again inside OpenMP target regions.

Study notes: Struct-wrapped long double is copied out with aligned `memcpy`, while scalar long double is loaded directly after 16-byte alignment in IEEE mode.
