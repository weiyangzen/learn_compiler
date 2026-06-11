# Research: sources/llvm-project/clang/test/Index/Core/no-templated-canonical-decl.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Core/no-templated-canonical-decl.cpp`
Purpose: targeted regression that a template with a template-template parameter (`template <template <typename> class A> class B`) indexes with the expected canonical declaration rather than a malformed templated canonical decl. Dependency/integration: driven by `c-index-test core -print-source-symbols -include-locals`; risk is narrow but sensitive to USR/canonicalization logic for higher-order templates.
