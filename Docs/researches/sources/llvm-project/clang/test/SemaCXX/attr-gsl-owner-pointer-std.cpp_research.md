# Research: sources/llvm-project/clang/test/SemaCXX/attr-gsl-owner-pointer-std.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-gsl-owner-pointer-std.cpp`
Purpose: AST-dump test for implicit GSL `Owner`/`Pointer` attribute inference on standard-library-like types in namespace `std`. Important symbols are `any`, `vector<T>::iterator`, `set/map/unordered_*` iterator aliases, `list` with explicit override, and forward declarations like `basic_regex`, `reference_wrapper`, and `span`. Integration role is library-type heuristic annotation and precedence of explicit attributes over inferred ones.
