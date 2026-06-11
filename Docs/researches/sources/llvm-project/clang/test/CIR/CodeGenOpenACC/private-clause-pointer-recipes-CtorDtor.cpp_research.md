# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-pointer-recipes-CtorDtor.cpp

Source group: `group-005088-ed9cb1c13db2`
Grouped report: `Docs/researches/groups/group-005088-ed9cb1c13db2_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-pointer-recipes-CtorDtor.cpp`
- Purpose: verifies OpenACC CIR privatization recipes for pointer-based shapes when the pointed-to element type has explicit constructor, copy constructor, and destructor requirements.
- Configuration: same compile-only `RUN:` harness with CIR emission and `FileCheck`.
- Important symbols: `struct CtorDtor` with declared ctor/copy ctor/dtor, templated `do_things`, and recipes for `OnePtr`, `TwoPtr`, and `ThreePtr`. Checked calls include `_ZN8CtorDtorC1Ev` and `_ZN8CtorDtorD1Ev`.
- Dependencies and IR features: beyond allocation and bounds extraction, this file depends on `acc.private.recipe ... init { ... } destroy { ... }` support, nested `cir.for` loops, reverse-order teardown using `cir.sub`/`cir.dec`, and record-pointer CIR types like `!rec_CtorDtor`.
- Integration role: this is the lifecycle-heavy counterpart to the trivial-type tests. It validates that CIR emits initialization for bounded privates and symmetric destruction for constructed elements, including correct reverse iteration through multidimensional layouts.
- Risks: highest maintenance cost in the group. It asserts full control-flow structure for nested init and destroy regions, so any refactor in lowering order, loop canonicalization, or destruction sequencing will break it even if semantics stay correct.
- Study notes: the key distinction is that bounded privatization of class objects is a two-phase recipe: first build the pointer lattice and backing storage, then run ctor loops; destruction mirrors that in reverse bounds order. Unbounded `private(ptr)` recipes only allocate the top-level pointer object and yield.
