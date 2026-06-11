# Research: sources/llvm-project/llvm/include/llvm/Analysis/VecFuncs.def

Source group: `group-006164-ff27f231a1ab`
Grouped report: `Docs/researches/groups/group-006164-ff27f231a1ab_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/VecFuncs.def`
- Macro-driven data table that maps scalar math functions and LLVM math intrinsics to vector-library entry points, vectorization factors, ABI prefixes, masking behavior, and sometimes calling convention.
- Core macro/config surface: `FIXED`, `SCALABLE`, `NOMASK`, `MASKED`, `NOCC`, and consumer-supplied `TLI_DEFINE_VECFUNC`. The file is meant to be included repeatedly under different `TLI_DEFINE_*` selectors.
- It contains per-library/per-platform blocks for Accelerate, Darwin `libsystem_m`, x86 `libmvec`, AArch64 `libmvec`, MASSV, SVML, SLEEF variants, ArmPL, AMDLibM, and scalable/RISCV SLEEF mappings.
- Integration role: this is effectively source data for vector-function databases used by `TargetLibraryInfo`-adjacent code and vectorizers when replacing scalar calls with ABI-compatible vector calls.
- Dependencies are implicit rather than included: consumers must provide compatible macro signatures and types such as `ElementCount`, `std::optional`, and `CallingConv`.
- Risks: the macro arity changes across blocks, especially where masked/scalable forms add calling convention fields; ABI prefix or mask mismatches would silently break vector call selection; duplicate scalar names intentionally coexist across widths and ABIs.
- Study notes: treat this as declarative metadata, not logic. To understand behavior, pair it with the code that defines `TLI_DEFINE_VECFUNC` and the VFABI/vector-library lookup code.
