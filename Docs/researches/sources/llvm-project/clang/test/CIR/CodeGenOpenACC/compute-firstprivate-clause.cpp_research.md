# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-firstprivate-clause.cpp

Source group: `group-005075-d5c2d4e5510d`
Grouped report: `Docs/researches/groups/group-005075-d5c2d4e5510d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/compute-firstprivate-clause.cpp`
- Purpose: C++ counterpart to the C `firstprivate` test, adding copy constructors, non-default constructors, destructors, and bounded arrays of class types.
- Important configuration: emits CIR to `%t.ll` first, then runs `FileCheck` on the saved file; otherwise same frontend flags.
- Important symbols: `NoCopyConstruct`, `CopyConstruct`, `NonDefaultCtor`, `HasDtor`, generated firstprivate recipes for each scalar/object/array case, and `extern "C" void acc_compute()`.
- Dependencies and integration role: validates that C++ object semantics flow into both scalar-object recipes and bounded-array recipes. Constructor calls appear in array-element copy loops for `CopyConstruct`; destructor loops appear in reverse for `HasDtor`; non-default constructors are used for private initialization but `firstprivate` copies use `cir.copy`.
- Coverage highlights: standalone object `firstprivate`, mixed multi-object regions, array-element and array-section firstprivate for each class kind, and destructor handling for array recipes.
- Risks: very high maintenance cost because it fixes exact constructor/destructor call placement, iteration direction for destruction, and mangled recipe names. Any ABI or CIR control-flow refactor can break many checks.
- Study notes: this is the most complete reference for how CIR models `firstprivate` on C++ aggregates and arrays. The destroy recipe for `HasDtor` is particularly instructive because it walks the privatized slice backwards before leaving the region.
