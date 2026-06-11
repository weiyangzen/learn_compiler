# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-reduction-clause-outline-ops.cpp

Source group: `group-005074-23c9df78dd90`
Grouped report: `Docs/researches/groups/group-005074-23c9df78dd90_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-reduction-clause-outline-ops.cpp`

- Purpose: regression test for Clang CIR OpenACC lowering of `parallel loop reduction(...)` when the reduced type is a nontrivial C++ record (`HasOperatorsOutline`) with overloaded operators, destructor, assignment, and array/subarray reductions.
- Important symbols/configuration: `HasOperatorsOutline` declares fields `i/u/f/d/b`, a destructor, copy assignment, overloaded `operator+=`, `*=`, `&=`, `|=`, `^=`, `&&`, `||`, and `<` for min/max selection. `acc_combined<T>()` instantiates many reduction forms on `T someVar`, `T someVarArr[5]`, and bounded array sections like `someVarArr[2]`. The `RUN:` line uses `%clang_cc1 -fopenacc -emit-cir -fclangir` and `FileCheck`.
- Dependencies visible in the checks: CIR ops (`cir.alloca`, `cir.get_member`, `cir.store`, `cir.ptr_stride`, `cir.for`, `cir.do`, `cir.ternary`, `cir.call`), OpenACC dialect ops (`acc.reduction.recipe`, `acc.get_lowerbound`, `acc.get_upperbound`, `acc.yield`), and C++ ABI/mangling for outlined operator calls and destructor/assignment (`_ZpL...`, `_ZN19HasOperatorsOutlineD1Ev`, `_ZN19HasOperatorsOutlineaSERKS_`).
- Integration role: validates the codegen contract for reduction recipe synthesis in CIR, especially the three recipe phases: `init`, `combiner`, and `destroy`. It covers scalar reductions, full-array reductions, and bounded array-section reductions, showing how OpenACC bounds metadata is threaded into recipes via `!acc.data_bounds_ty`.
- Behavioral details worth studying: identity initialization varies by operator (`0`, `1`, all-ones, extremal min/max values, boolean `true/false`), min/max combine via `operator<` plus assignment instead of a direct arithmetic operator, and array combines iterate elementwise while destruction walks backward through constructed elements or bounded subranges.
- Risks/maintenance notes: this test is highly coupled to exact CIR textual form, mangled names, field indices, and loop structure, so harmless refactors in CIR lowering can cause churn. It also leaves the final `someVarArr[1:1]` reduction cases unchecked, so presence is exercised but not asserted here.
