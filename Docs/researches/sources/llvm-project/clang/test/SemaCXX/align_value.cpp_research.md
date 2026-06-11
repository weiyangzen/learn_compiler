# Research: sources/llvm-project/clang/test/SemaCXX/align_value.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/align_value.cpp`
Purpose: checks `align_value` attribute appertainment, power-of-two validation, template dependence, and a prior crash case. Key symbols are `aligned_double`, template `x<T,Q>`, `nope<T,Q>`, and `GH26612::f` where the attribute is misapplied to non-pointer/reference types. Integration role is attribute validation and template instantiation diagnostics; study note: the double-warning in `GH26612` is intentional and documents current behavior.
