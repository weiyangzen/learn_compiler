# Research: sources/llvm-project/clang/test/Coverage/cxx-language-features.inc

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/Coverage/cxx-language-features.inc`
- Purpose: C++ feature corpus supplementing the C corpus with namespaces, inheritance, templates, concepts, friends, variable templates, and using declarations.
- Important symbols/config: `Derived1`, `ClassTemplateSpecialization`, `ClassTemplatePartialSpecialization`, concepts `True`/`Concept`, constrained functions.
- Dependencies/integration/risk: Shared by AST/coverage tests. Study note: includes modern C++20 concepts specifically to keep printers/dumps current.
