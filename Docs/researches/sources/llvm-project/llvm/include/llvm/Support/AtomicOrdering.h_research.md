# Research: sources/llvm-project/llvm/include/llvm/Support/AtomicOrdering.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/AtomicOrdering.h`
Defines LLVM’s atomic ordering enums for both C ABI interoperability (`AtomicOrderingCABI`) and LLVM IR semantics (`AtomicOrdering`), plus lattice helpers and conversions. Integration role is central to IR parsing/printing, memory-model reasoning, and ABI interaction; deleted relational operators prevent naïve total-order comparisons on enums. Risk points are the reserved hole at numeric value `3` in `AtomicOrdering` and the custom lattice behavior in `isStrongerThan`/`getMergedAtomicOrdering`.
