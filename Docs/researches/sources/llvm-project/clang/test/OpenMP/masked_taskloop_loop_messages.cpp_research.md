# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_loop_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_loop_messages.cpp`
Canonical-loop-form validator for `masked taskloop`, covering integer and iterator induction variables, init/condition/increment shape, step direction consistency, disallowed `break`/`return`, exception behavior, range-for rejection in OpenMP 4.5 mode, and template-instantiated iterator math. Key symbols are the iterator helper classes (`GoodIter`, `Iter0`, `Iter1`) and the many expected notes about step polarity. This integrates deeply with Clang’s OpenMP loop canonicalization; it is high-value study material for understanding what the frontend considers a legal taskloop iteration space.
