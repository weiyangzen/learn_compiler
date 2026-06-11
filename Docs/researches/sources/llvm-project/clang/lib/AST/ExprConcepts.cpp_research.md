# Research: sources/llvm-project/clang/lib/AST/ExprConcepts.cpp

Source group: `group-004831-300a45c6427b`
Grouped report: `Docs/researches/groups/group-004831-300a45c6427b_research.md`

## `sources/llvm-project/clang/lib/AST/ExprConcepts.cpp`
Implements AST support for C++ concepts expressions, chiefly `ConceptSpecializationExpr` and `RequiresExpr`. It handles storage, dependence computation, and satisfaction/error state capture for concept checks and requires-expressions.

Important symbols/configuration include `ConceptSpecializationExpr::Create`, the overload that accepts explicit `Dependent` / `ContainsUnexpandedParameterPack` flags, `concepts::ExprRequirement::ReturnTypeRequirement::getTypeConstraint()`, `RequirementContainsError`, and `RequiresExpr` constructors/factories. `ConceptSpecializationExpr` stores an optional `ASTConstraintSatisfaction` clone via `ASTConstraintSatisfaction::Create`, and `RequiresExpr` computes `IsSatisfied`, `ExprDependence::UnexpandedPack`, `ExprDependence::ValueInstantiation`, and `ExprDependence::Error` from visible local parameters and requirements.

Integration role: this is the AST-side bridge from semantic concept satisfaction results into persistent expression nodes later queried by diagnostics, template instantiation, and constraint checking. Risks are mostly in dependence/satisfaction bookkeeping: the file already carries a FIXME noting incorrect instantiation-dependence handling when parameters are dependent but requirements are not. Study notes: the interesting part is not syntax storage but how constraint satisfaction and invalidity are folded into compact AST flags without re-running semantic analysis.
