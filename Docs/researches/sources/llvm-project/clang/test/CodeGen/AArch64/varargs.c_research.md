# Research: sources/llvm-project/clang/test/CodeGen/AArch64/varargs.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/varargs.c`
- Purpose: exhaustive AArch64 varargs codegen regression test for `va_arg`/`va_start`, covering little-endian and big-endian triples. It checks scalar, vector-register, indirect aggregate, HFA, alignment-affected typedef/struct cases, empty records, and the exact `__va_list` field accesses at offsets 0/8/16/24/28.
- Important symbols/integration: global `va_list the_list`; functions like `simple_int`, `aligned_int`, `simple_hfa`, many attribute-driven typedef cases, and `check_start` validating `llvm.va_start`. Main dependencies are `<stdarg.h>`, target ABI lowering, `llvm.ptrmask.p0.i64`, and `FileCheck`; risk is brittleness to deliberate IR refactors because the test encodes exact offset math, stack bumps, BE address adjustments, and when aggregates become indirect or `sret`.
