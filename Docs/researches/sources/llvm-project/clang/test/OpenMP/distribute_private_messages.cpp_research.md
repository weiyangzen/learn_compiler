# Research: sources/llvm-project/clang/test/OpenMP/distribute_private_messages.cpp

Source group: `group-005863-e8440cdcb045`
Grouped report: `Docs/researches/groups/group-005863-e8440cdcb045_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_private_messages.cpp`
- Purpose: diagnostic regression test for `private(...)` on plain `#pragma omp distribute`, with some nested `target`/`teams` cases to test data-sharing interactions.
- Important configuration: x86_64 Apple triple, `-verify`, both full OpenMP and simd-only parsing; malformed `allocate(...)` fragments are intentionally attached to one pragma to stress parser recovery.
- Important symbols: `S1`-`S5`, globals `a/b/ba/c/ca/f/h`, `threadprivate(h)`, `omp_default_mem_alloc`, and local reference `j`.
- Coverage: syntax errors, invalid expressions in variable lists, incomplete types, const-qualified objects/arrays, shared/static data (`S2::S2s`), private constructors, threadprivate rejection, illegal `shared` clause on `distribute`, and nested cases where `firstprivate` is rejected because the variable is predetermined private.
- Integration role: exercises plain `distribute` clause legality and how `private` interacts with enclosing `teams`, `target`, `parallel`, and `reduction` regions.
- Risks: these checks rely on precise data-sharing classification from surrounding regions; a change in predetermined-sharing rules will affect many lines at once.
- Study notes: good file for understanding that `distribute` supports a smaller clause set than combined constructs, and that references like `j` are accepted/rejected based on the referenced object’s sharing state.
