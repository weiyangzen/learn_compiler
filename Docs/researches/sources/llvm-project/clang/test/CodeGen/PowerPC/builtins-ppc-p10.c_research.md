# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p10.c

Source group: `group-005171-fa96151dc886`
Grouped report: `Docs/researches/groups/group-005171-fa96151dc886_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p10.c`
- Purpose: small Power10 builtin smoke test ensuring scalar builtins lower to the expected LLVM intrinsics.
- Configuration: requires PPC target registration; one `RUN:` line compiles for `powerpc64-unknown-unknown` with `-target-cpu pwr10` and checks emitted IR with `FileCheck`.
- Important symbols: globals `ulla`, `ullb`; functions `test_pdepd`, `test_pextd`, `test_cfuged`, `test_cntlzdm`, `test_cnttzdm`.
- Dependencies: Power10-only builtins `__builtin_pdepd`, `__builtin_pextd`, `__builtin_cfuged`, `__builtin_cntlzdm`, `__builtin_cnttzdm`; expected LLVM intrinsics are `@llvm.ppc.pdepd`, `pextd`, `cfuged`, `cntlzdm`, `cnttzdm`.
- Integration role: basic front-end coverage that these builtin spellings are accepted for `pwr10` and mapped directly rather than expanded through generic IR.
- Risks: minimal semantic coverage; the test only proves intrinsic selection, not operand constraints, diagnostics, or runtime behavior.
- Study notes: this file is the scalar counterpart to the much broader vector Power10 coverage in `builtins-ppc-p10vector.c`.
