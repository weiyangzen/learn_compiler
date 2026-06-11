# Research: sources/llvm-project/clang/test/SemaCXX/no_destroy.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/no_destroy.cpp`
Validates `-fc++-static-destructors=` modes and `[[clang::no_destroy]]` / `[[clang::always_destroy]]` attributes against private destructors and storage duration constraints. Key symbols are `SecretDestructor`, storage-class combinations, attribute incompatibility, and array/object cases. Integration role is Sema for attribute legality plus static/thread-local destruction policy; risk is mode-specific diagnostics.
