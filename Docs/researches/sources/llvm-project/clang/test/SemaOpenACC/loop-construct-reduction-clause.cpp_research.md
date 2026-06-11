# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-reduction-clause.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-reduction-clause.cpp`
Semantic checker for reduction-variable validity and reduction/gang interaction rules. It establishes that valid reduction items may be scalars, composites of scalars, arrays, sub-arrays, and elements, but rejects composites containing nested composites (`CompositeHasComposite::COS`) and tracks nested-note provenance to the offending field or array element type. It also enforces operator consistency across nested reductions, forbids combining `reduction` with `gang(dim>1)`, and extends that restriction to `parallel num_gangs(...)` when more than one gang dimension is present; template versions ensure the same logic survives dependent constants. This is a high-value conformance file because it cross-couples type analysis, nesting analysis, and compute-construct context.
