# Research: sources/llvm-project/flang/lib/Semantics/check-data.cpp

## Purpose

Implements semantic analysis for `DATA` statements. It validates each data object independently of its values, handles data implied-do index scoping for expression analysis, rejects nonstandard or invalid initialized entities, accumulates valid data initializations, and converts them into static symbol initializers.

## Important APIs/data structures

- `DataChecker::Enter/Leave(const parser::DataImpliedDo &)` registers and unregisters implied-do indices in the local `ExpressionAnalyzer`.
- `DataVarChecker` is an `evaluate::AllTraverse` visitor over analyzed expressions. It validates symbols, components, array refs, substrings, coarray refs, subscripts, and function refs in DATA objects.
- `IsValidDataObject(...)` rejects constants and accepts variables or procedure pointers.
- `DataChecker::Leave(DataIDoObject)` validates objects inside DATA implied-do loops and enforces that structure components are subscripted.
- `DataChecker::Leave(DataStmtObject)` validates ordinary data-statement objects or delegates implied-do handling to its own hooks.
- `AccumulateDataInitializations(...)` collects valid initialization records, and `ConvertToInitializers(...)` emits final symbol initializers.

## Control flow

When entering a DATA implied-do, the checker finds the loop-control name, derives an integer kind from the symbol when possible, and registers the source name as an implied-do index with expression analysis. On leaving, it removes that implied-do index.

For each data object, expression analysis produces a `SomeExpr`; `DataVarChecker` traverses it. The checker rejects procedures unless procedure pointers are accepted as an extension, host- or use-associated first symbols, dummy arguments, function results, automatic variables, allocatables, previously initialized objects, construct associations, inappropriate pointer targets, non-rightmost pointer components, coindexed variables, nonconstant subscripts, and function references outside allowed subscript contexts. If an object fails validation, `currentSetHasFatalErrors_` is set. At `Leave(DataStmtSet)`, only error-free sets are accumulated.

`Leave(EntityDecl)` separately handles declaration syntax that contains data-statement value lists and accumulates them for the declared symbol. `CompileDataInitializationsIntoInitializers` performs the final conversion after all statement-level accumulation is complete.

## Dependencies

The implementation depends on `data-to-inits.h`, evaluate traversal, parser parse-tree/tools, semantic tools, and expression analysis. It uses semantic predicates such as `IsProcedure`, `IsPointer`, `IsHostAssociated`, `IsUseAssociated`, `IsDummy`, `IsAutomatic`, `IsAllocatable`, `IsInitialized`, `IsInBlankCommon`, and `IsProcedurePointer`.

## Integration points

This checker is the semantic front end for the `data-to-inits` machinery. It uses a dedicated `ExpressionAnalyzer` so DATA implied-do variables can be represented correctly while analyzing object designators. The resulting `DataInitializations` later feed the static initializer conversion used by symbol semantics and lowering.

## Risks

DATA semantics have legacy extension paths. Procedure pointers and blank COMMON objects are accepted only when `DataStmtExtensions` is enabled, otherwise they are errors. Constant-subscript checks intentionally accept unbound implied-do indices; tightening constant-expression rules without this exception would break valid DATA implied-do cases. Pointer-component traversal is stateful and distinguishes rightmost pointer components from non-rightmost ones, so changes to traversal order are risky.

## Test/build signals

Tests should cover DATA objects that are host/use associated, dummy, automatic, allocatable, already initialized, construct-associated, pointer components, coindexed, function references, and nonconstant subscripts. Additional tests should cover implied-do component subscripting, procedure pointer and blank COMMON extensions, declaration initialization lists, accumulation suppression after fatal errors, and conversion to final initializers. Build signals are successful linkage with `data-to-inits` and evaluate traversal templates.
