# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-pointer-array-recipes-int.cpp

Source group: `group-005088-ed9cb1c13db2`
Grouped report: `Docs/researches/groups/group-005088-ed9cb1c13db2_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-pointer-array-recipes-int.cpp`
- Purpose: same pointer-array/private-clause coverage as the previous file, but for scalar `int`, validating the non-class path.
- Configuration: identical `RUN:` setup with `clang_cc1`, OpenACC enabled, CIR emission, and `FileCheck`.
- Important symbols: templated `do_things`, concrete `use(A, B)`, and recipe symbols like `@privatization__Bcnt2__ZTSA5_Pi`, `@privatization__ZTSPA5_i`, `@privatization__ZTSPA5_Pi`.
- Dependencies and IR features: uses the same CIR/OpenACC allocation and bounds ops, but recipes target `!s32i` or containers of `!s32i` rather than record types. There are no constructor/destructor calls.
- Integration role: establishes the baseline lowering for primitive element types across the same matrix of pointer/array shapes, so class-specific initialization behavior can be compared against a scalar control case.
- Risks: same brittleness around hard-coded sizes and alignment, plus duplicated expectations across many nearly identical shapes. A few checks look especially typo-prone because they differ only by mangled type suffixes.
- Study notes: compared with the `NoOps` array-recipe file, this one mainly verifies storage layout and pointer graph construction. The absence of init/destroy sections is itself the behavior under test for trivial scalar payloads.
