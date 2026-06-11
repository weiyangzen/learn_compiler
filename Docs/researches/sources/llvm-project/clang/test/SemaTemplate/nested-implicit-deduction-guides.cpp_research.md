# Research: sources/llvm-project/clang/test/SemaTemplate/nested-implicit-deduction-guides.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/nested-implicit-deduction-guides.cpp`
Exercises implicit deduction guides for nested class templates in C++20, including defaulted template parameters, NTTP constraints, concepts, requires-clauses, and initializer-list-style construction. Key symbols are `S<T>::N`, `default_ftd_argument::B`, `non_type_param::B`, `concepts::B`, `requires_clause::B`, and failing constrained `nested_init_list<int>::concept_fail`. Integration role is CTAD synthesis for nested templates; risk is guide generation and constraint propagation.
