# Research: sources/llvm-project/clang/test/Analysis/builtin-functions.cpp

Source group: `group-005037-9ce4c615527d`
Grouped report: `Docs/researches/groups/group-005037-9ce4c615527d_research.md`

## `sources/llvm-project/clang/test/Analysis/builtin-functions.cpp`
Purpose: checks analyzer modeling of builtin-like library helpers and compiler builtins on Darwin and MSVC triples. Important coverage includes `__builtin_addressof`, `std::addressof`/`__addressof`, forwarding/move helpers, `__builtin_object_size`, `__builtin_assume`, Windows `__assume`, and `__builtin_constant_p`; it depends on `Inputs/system-header-simulator-cxx.h`. Integration role: validates evaluator precision and no-side-effect handling for builtin queries. Risks/study notes: the `object_size` cases intentionally show the analyzer cannot compute all values, but it must still avoid evaluating side effects like `i++`.
