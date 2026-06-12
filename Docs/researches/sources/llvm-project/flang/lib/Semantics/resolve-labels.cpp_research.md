# Research: sources/llvm-project/flang/lib/Semantics/resolve-labels.cpp

## Purpose

This file validates Fortran statement labels after parsing. It classifies labeled statements, records label definitions and label references per program unit, tracks a proxy model of construct scopes, validates construct and subprogram end-name consistency, and checks constraints for branch targets, labeled `DO` termination, `FORMAT` references, `ASSIGN`, and branch-into-construct behavior.

## Important APIs/data structures

- `ValidateLabels(SemanticsContext &, const parser::Program &)` is the exported entry point. It returns true when no fatal label-related semantic error remains.
- `TargetStatementEnum` classifies label target capabilities: `Do`, `Branch`, `Format`, `CompatibleDo`, and `CompatibleBranch`.
- `LabeledStmtClassificationSet` is an enum set describing which target roles a labeled statement can satisfy.
- `ProxyForScope` is an integer proxy for semantic scopes because the parse tree does not carry the exact semantic scope model needed for label checking.
- `ScopeInfo` records parent proxy, whether exterior `GOTO` into the scope is fatal, and nesting depth.
- `LabeledStatementInfoTuplePOD` stores a target label's proxy scope, source location, target classification flags, and whether it is an executable construct end statement.
- `TargetStmtMap` maps `parser::Label` to labeled statement info.
- `SourceStatementInfoTuplePOD` records each label reference with the referenced label, source proxy scope, and source location.
- `UnitAnalysis` holds per-program-unit lists for `DO` references, `FORMAT` references, other branch references, `ASSIGN` references, target labels, and the proxy scope model.
- `ParseTreeAnalyzer` is the parser visitor that gathers labels, references, construct names, and scope proxies.

## Control flow

`ValidateLabels` runs `LabelAnalysis`, which walks the whole `parser::Program` with `ParseTreeAnalyzer`, then passes the collected analysis to `CheckConstraints`.

During traversal, `ParseTreeAnalyzer` starts a new `UnitAnalysis` for each program unit or internal/module subprogram. It intercepts labeled statements, classifies them through `ConstructBranchTargetFlags`, and records target definitions. It records references from labeled `DO`, `GOTO`, computed/assigned `GOTO`, arithmetic `IF`, `ASSIGN`, alternate returns, I/O labels, and `FORMAT` label uses. It also maintains proxy scopes around constructs such as `DO`, `IF`, `SELECT`, `BLOCK`, `CRITICAL`, `CHANGE TEAM`, `WHERE`, `FORALL`, and interface/type-definition disposable label maps.

After collection, `CheckConstraints` iterates per-program-unit analysis. `CheckLabelDoConstraints` validates that each labeled `DO` target exists, follows the `DO` statement, is in the correct inclusive scope, and can legally terminate a loop; it also records loop-body ranges, warns on old-style compatible terminations, checks branches into loop bodies, and verifies proper nesting. `CheckBranchConstraints` validates branch scope legality and target class. `CheckDataTransferConstraints` checks `FORMAT` label references. `CheckAssignConstraints` allows `ASSIGN` targets that are branch targets or `FORMAT`s.

The visitor also validates construct/subprogram naming while walking: optional end names must match corresponding start names, named intermediate statements such as `ELSE`/`CASE` must match named constructs, and main program names are uppercased before comparison.

## Dependencies

- Parser dependencies include `parse-tree-visitor.h`, many `parser::Statement<T>` node variants, `parser::Walk`, labels, names, source blocks, and parse-tree wrapper traits.
- Semantic dependencies are mostly diagnostic: `SemanticsContext::Say`, `Warn` through language-feature warnings, fatal-error state, and parser diagnostic literal suffixes.
- Common utilities provide enum sets, tuple/type-list queries, indirection detection, and type traits.
- The file uses source ordering through `parser::CharBlock` pointer positions to determine lexical order and loop-body containment.

## Integration points

- Called from semantic validation on the full `parser::Program`, unlike directive resolution which operates per program unit.
- Supplies diagnostics before later compilation stages rely on legal control-flow labels.
- Uses `SemanticsContext::ShouldWarn` and language features such as `BranchIntoConstruct`, `OldLabelDoEndStatements`, and `BadBranchTarget` to distinguish hard errors from compatibility warnings.
- Does not use real `Scope` objects; its proxy scope model is local to label analysis and based on parse-tree traversal.

## Risks

- Scope proxy maintenance must exactly match Fortran control-flow rules. If a new construct is added without proper `PushScope`, `PopScope`, or `SwitchToNewScope` handling, branches may be accepted or rejected incorrectly.
- Label target classification is compile-time template logic over statement node types. Parser node refactors can silently change classification behavior if overloads no longer match.
- Source-position comparisons use `CharBlock` pointer ranges. This is efficient but assumes cooked source ordering remains valid for all relevant parse-tree nodes.
- Program-unit END labels are preprocessed before internal subprogram traversal to put them in the correct unit slot; changes to program-unit tuple layout could break that special case.
- Disposable maps for interface bodies and derived type definitions enforce local distinctness but keep those labels out of branch target maps; missing a similar inclusive scope would leak invalid targets.
- Main-program name comparison mutates source spelling to uppercase through `const_cast`, which is intentionally narrow but fragile if source buffers become immutable.

## Test/build signals

- Useful tests include duplicate labels, out-of-range labels, missing labels, illegal branch targets, `FORMAT` label misuse, `ASSIGN` to invalid target, branches into blocks/constructs, compatible old-style `DO` endings, improperly nested labeled `DO` loops, and mismatched construct/subprogram end names.
- Warning-mode tests should cover `BranchIntoConstruct`, `OldLabelDoEndStatements`, and `BadBranchTarget` feature gates.
- Build health depends on parser node type coverage for `IsLegalDoTerm`, `IsLegalBranchTarget`, and construct-name extraction in `GetStmtName`.
- The exported result should become false when `SemanticsContext` contains fatal label diagnostics.
