# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-pwr10-64bit.c

Source group: `group-005172-3829a2166721`
Grouped report: `Docs/researches/groups/group-005172-3829a2166721_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-pwr10-64bit.c`
- Purpose: validates that Power10 64-bit-only bit extract/deposit builtins are accepted only on supported targets and features, and lower to the proper intrinsics.
- Configuration: positive runs on 64-bit Linux and AIX Power10; negative runs on 32-bit PowerPC and on non-Power10 CPUs.
- Important symbols: `test_xlcompat()` and global `ull`.
- Dependencies: `__builtin_pextd`, `__builtin_pdepd`, and LLVM intrinsics `@llvm.ppc.pextd` / `@llvm.ppc.pdepd`.
- Integration role: guards frontend target gating more than backend behavior.
- Risks: diagnostics are matched by exact wording, so target-feature message changes will break the test.
- Study notes: this file clearly separates two failure modes: architecture width (`only available on 64-bit targets`) versus missing ISA 3.1 feature (`needs target feature isa-v31-instructions`).
