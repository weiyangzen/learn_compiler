# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-firstprivate-clause.cpp

Source group: `group-005070-771707a6b92c`
Grouped report: `Docs/researches/groups/group-005070-771707a6b92c_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/combined-firstprivate-clause.cpp`
- Purpose: comprehensive C++ firstprivate lowering test, including recipe generation for scalars, records with/without copy ctors, destructors, non-default ctors, and bounded array sections.
- Important symbols/configuration: top-level `CHECK` blocks validate emitted `acc.firstprivate.recipe` definitions for `int`, `float`, several structs, and array types. `acc_combined()` then checks `acc.firstprivate` use on scalars and slices like `someIntArr[1]` and `someIntArr[1:1]`.
- Dependencies: CIR record operations (`cir.copy`, ctor/dtor `cir.call`), array traversal helpers (`array_to_ptrdecay`, `ptr_stride`, `cir.for`), ACC recipe ops (`acc.firstprivate.recipe`, `acc.get_lowerbound`, `acc.get_upperbound`), and combined region lowering.
- Integration role: this file defines the core recipe-generation contract for CIR OpenACC firstprivate semantics, including destruction of privatized objects and bounded subsection copying.
- Risks: the recipe checks are tightly coupled to current implementation strategy, especially explicit loops for array copying/destruction and exact constructor/destructor selection; wide scope means failures may reflect either recipe emission or use-site wiring.
- Study notes: the most important pattern is that firstprivate is split into reusable recipes plus per-use `acc.firstprivate ... recipe(...)`; array sections carry `acc.data_bounds_ty` into recipe init/copy/destroy blocks, enabling bounded element-wise copy and reverse-order destruction for destructible element types.
