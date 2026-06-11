# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-vector-clause.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-vector-clause.cpp`
Semantic diagnostics for vector clauses. It requires integer-type expressions for `vector`/`length`, forbids `length:` on loops associated with `serial`, forbids loop-level `vector(length:...)` under `kernels vector_length(...)`, and rejects nested `vector`, `worker`, or `gang` loops inside the dynamic region of an enclosing `vector` loop unless shielded by an intervening compute construct. Templates cover dependent integer, non-integer, and conversion cases; the main integration point is region-based exclusivity checking for scheduling clauses.
