# Research: sources/llvm-project/clang/lib/Sema/SemaConcept.cpp

Source group: `group-004966-ebd5c869f30f`
Grouped report: `Docs/researches/groups/group-004966-ebd5c869f30f_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaConcept.cpp`
Purpose: implements Clang semantic analysis for C++ constraints/concepts: validating atomic constraint expressions, normalizing constraint syntax into `NormalizedConstraint` trees, checking satisfaction under template substitution, diagnosing failures, and performing subsumption/partial-ordering comparisons.

Important symbols/configuration:
- `LogicalBinOp`: normalizes builtin / overloaded `&&` and `||` so constraint code can recurse uniformly and rebuild bool AST nodes.
- `Sema::CheckConstraintExpression`: enforces atomic-constraint shape (`bool` constant expression), with parser-recovery hints for likely missing parentheses.
- `ConstraintSatisfactionChecker`: main evaluator for `AtomicConstraint`, `FoldExpandedConstraint`, `ConceptIdConstraint`, and `CompoundConstraint`; handles substitution, constant evaluation, short-circuiting, and optional rebuilt expression output.
- `HashParameterMapping` + `UnsubstitutedConstraintSatisfactionCache` / `SatisfactionCache`: memoization keys for unsubstituted constraint satisfaction and final satisfaction results.
- `SubstituteParameterMappings`: computes/substitutes concept parameter mappings used by normalization and subsumption.
- `SubsumptionChecker`: converts normalized constraints to DNF/CNF over canonicalized literals and implements `[temp.constr.order]` subsumption, including C++26 fold-expanded constraints.
- Language/version gates: C++26 fold normalization only when `getLangOpts().CPlusPlus26`; parser precedence checks rely on `OperatorPrecedence`.

Dependencies:
- Heavily coupled to AST constraint nodes (`ASTConcept.h`, `ExprConcepts.h`), template substitution/deduction (`Template.h`, `TemplateDeduction.h`), `TreeTransform`, diagnostics, and function/lambda scope machinery.
- Uses `llvm::FoldingSetNodeID`, `DenseMap`, `SmallVector`, `SaveAndRestore`, `TimeTraceScope`.

Integration role:
- Central Sema entrypoints: `CheckConstraintSatisfaction`, `CheckFunctionConstraints`, `CheckFunctionTemplateConstraints`, `EnsureTemplateArgumentListConstraints`, `AreConstraintExpressionsEqual`, `IsAtLeastAsConstrained`, `MaybeEmitAmbiguousAtomicConstraintsDiagnostic`.
- Feeds overload resolution, redeclaration equivalence, template partial ordering, and concept diagnostics.
- Bridges AST normalization and semantic evaluation: concept-ids are expanded to referenced concept constraint-expressions, then wrapped back in `ConceptIdConstraint` for diagnostics/caching.

Risks:
- Cache correctness is subtle: keys combine canonical expr profiles, pack substitution indices, and parameter mappings; any missed dependence could mis-cache results.
- Recursion/self-dependence protection (`DiagRecursiveConstraintEval`, satisfaction stack) is essential to avoid infinite evaluation.
- Fold-expanded constraints and pack handling are fragile, especially `RemoveNonPackExpansionPacks` / `ArgPackSubstIndex` interactions.
- Diagnostics store serialized strings for substitution failures, not structured diagnostics, which is a fidelity/serialization compromise.

Study notes:
- Read in this order: `fromConstraintExpr`/normalization, `SubstituteParameterMappings`, `ConstraintSatisfactionChecker::Evaluate*`, then `SubsumptionChecker`.
- Pay attention to the distinction between “normalized constraint tree”, “parameter mapping”, and “substituted expression”; most complexity comes from keeping those layers separate.
- `ConceptIdConstraint` exists largely to preserve better diagnostics/caching around concept specializations even after normalization drills into the underlying concept definition.
