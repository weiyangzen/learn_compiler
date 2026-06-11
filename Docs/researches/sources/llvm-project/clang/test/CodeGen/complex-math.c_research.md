# Research: sources/llvm-project/clang/test/CodeGen/complex-math.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/complex-math.c`
- Purpose: large matrix test for complex arithmetic across scalar/complex combinations, precisions (`float`, `double`, `long double`), comparisons, target ABIs, and fast-math optimizations.
- Important symbols/configuration: many `add_*`, `sub_*`, `mul_*`, `div_*`, `eq_*`, `ne_*`, plus ARM/AArch64/SPIR-specific checks; multiplication expects inline formula with NaN-detection fallback to `__mul*3`; division usually expects `__div*3`, but AArch64 with `-ffast-math -complex-range=improved` expects expanded Smith-style division.
- Dependencies/integration/risk/study notes: this is a core integration test across Clang CodeGen, target ABI classification, compiler-rt/libgcc helper naming (`__mulsc3`, `__muldc3`, `__mulxc3`, `__multc3`, `__div*3`), and LLVM intrinsic use (`llvm.fabs` in improved division); risk is high brittleness but it intentionally documents canonical lowering choices.
