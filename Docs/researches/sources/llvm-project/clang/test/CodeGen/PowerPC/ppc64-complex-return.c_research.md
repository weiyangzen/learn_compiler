# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-complex-return.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-complex-return.c`
Purpose: Companion to `ppc64-complex-parms.c`, checking return ABI for `_Complex` values.

Important symbols/configuration: `foo_*` returns the argument unchanged; `bar_*` calls `foo_*` and extracts the real part. `TEST_F128` adds IEEE quad coverage.

Dependencies: Complex types and corresponding real-part library declarations.

Integration role: Ensures complex returns lower as LLVM aggregate returns `{T,T}` rather than hidden sret or packed scalars.

Risks: Any ABI shift for long double / `__float128` would surface here first. Checks rely on `extractvalue` from returned aggregate.

Study notes: This is a clean reference for how Clang models complex returns in IR across integer, float, and PPC-specific extended FP types.
