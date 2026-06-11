# Research: sources/llvm-project/clang/test/SemaCXX/lambda-capture-type-deduction.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lambda-capture-type-deduction.cpp`
Purpose: comprehensive suite for the type/value category of captured names in lambda bodies, `noexcept`, `requires`, attributes, nested lambdas, dependent contexts, init-captures, variadic captures, and parameter types derived from `decltype((capture))`. Symbols/config: `is_same`, `test_requires`, `gnu_attributes`, `dependent*`, `check_params`, namespaces `GH61267`, `GH65067`, `GH63675`, `GH115931`, `GH47400`, `GH84961`. Dependencies/integration: modern C++23 lambda semantics test with many dependent and concept-heavy scenarios. Risks/study: the central rule is that copy-captured names are lvalues referring to closure members, with `const` depending on `mutable`; most sections are variations on that invariant.
