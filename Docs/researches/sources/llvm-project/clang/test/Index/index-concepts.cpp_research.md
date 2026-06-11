# Research: sources/llvm-project/clang/test/Index/index-concepts.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-concepts.cpp`
Comprehensive concept/requires indexing suite for C++20. It covers requires clauses on functions/classes, named concepts (`Con1`, `ConWithLogicalAnd`, `ConTwoTemplateParams`), namespace-qualified concepts, constrained `auto`, trailing requires, requires-expressions with value/type/nested requirements, and concept-constrained compound requirements. Integration role is deep AST/index coverage for `ConceptDecl`, `ConceptSpecializationExpr`, `RequiresExpr`, `TemplateRef`, `NamespaceRef`, and dependent `TypeRef` nodes; risk is very high line sensitivity and dependence on `-std=gnu++20 -fno-delayed-template-parsing`.
