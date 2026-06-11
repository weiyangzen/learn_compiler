# Research: sources/llvm-project/clang/test/SemaCXX/cxx2c-placeholder-vars.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2c-placeholder-vars.cpp`
- Purpose: tests C++2c placeholder variable `_` semantics, especially ambiguity/redefinition rules and extension warnings before C++2c.
- Important symbols: local/static/global `_`, structured bindings with repeated `_`, lambda init-captures `_`, member placeholders, anonymous unions, template parameters named `_`, and AST dump checks in `GH114069`.
- Dependencies/configuration: C++2c with `-ast-dump`, `-Wunused-parameter`, `-Wunused`, and `-Wpre-c++26-compat`; `FileCheck` verifies constructor initializer rewriting.
- Integration role: covers name lookup, redeclaration, diagnostics, warning suppression, and AST representation for placeholder variables.
- Risks/study notes: biggest semantic difference is that multiple `_` declarations can coexist as placeholders but become ambiguous on use; the file deliberately probes many lookup surfaces.
