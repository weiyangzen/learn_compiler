# Research: sources/llvm-project/clang/test/AST/ast-dump-concepts.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-concepts.cpp`
Purpose: verifies AST dumping for C++20 concepts in constrained template parameters, requires-clauses, requires-expressions, constrained `auto`, variadic concepts, and using-shadowed concepts. Key symbols are concepts `unary_concept`, `binary_concept`, `variadic_concept`, struct `Foo`, and namespace cases `GH82628`, `constraint_auto_params`, `constraint_auto_return`. Integration is concept specialization AST construction and pretty-printing; risk is complexity around implicit concept-specialization decls, substituted template depths, and deduced constrained `auto`.
