# Research: sources/llvm-project/clang/test/Preprocessor/feature_tests.cpp

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/feature_tests.cpp`
Purpose: C++ counterpart for builtin/feature queries, adding `__has_constexpr_builtin`. Important symbols/configuration: C++-only builtins like `__array_rank`, MS-specific `__builtin_FUNCSIG`, constexpr builtin checks for math/vector builtins. Dependencies: C++ builtin registry and constexpr-capability metadata. Integration role: protects user-facing compile-time feature detection. Risks: constexpr builtin status can evolve and requires explicit test updates. Study notes: error cases at end cover malformed `__has_constexpr_builtin` usage.
