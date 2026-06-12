# Research: sources/llvm-project/flang/lib/Semantics/resolve-names-utils.h

## Purpose

This header declares utility functions, templates, and helper classes shared by Flang name resolution code. It provides contracts for parser-name resolution, generic-spec analysis, array/coarray spec analysis, equivalence-set validation, subprogram symbol remapping, and defined-operator mangling.

## Important APIs/data structures

- `Resolve(const parser::Name &, Symbol &)` and `Resolve(const parser::Name &, Symbol *)` record that a parser name resolves to a semantic symbol.
- `WithSeverity` creates a copy of diagnostic fixed text with a different severity.
- `IsIntrinsicOperator` and `IsLogicalConstant` identify operator/logical spellings in the current language-feature context.
- `EvaluateIntExpr` and `EvaluateInt64` are templates that analyze, fold, and integer-convert parser expressions.
- `GenericSpecInfo` exposes `kind()`, `symbolName()`, `Resolve(Symbol *)`, and stream dumping for analyzed `parser::GenericSpec` or `parser::DefinedOpName` nodes.
- `AnalyzeArraySpec`, `AnalyzeDeferredShapeSpecList`, and `AnalyzeCoarraySpec` return semantic `ArraySpec` objects from parser array/coarray syntax.
- `EquivalenceSets` owns a vector of completed equivalence sets and provides `AddToSet` plus `FinishSet` for validating and merging one source equivalence statement at a time.
- `SymbolAndTypeMappings` is forward-declared for callers that need to share mappings across subprogram-copy operations.
- `MapSubprogramToNewSymbols` copies a subprogram interface's dummy arguments/result into a new scope and remaps expressions.
- `MakeNameFromOperator`, `MangleSpecialFunctions`, and `MangleDefinedOperator` expose operator-name normalization/mangling utilities.

## Control flow

The header contains two inline template workflows. `EvaluateIntExpr` calls `AnalyzeExpr`, folds the result with the context folding context, unwraps an integer expression, and returns it as `MaybeIntExpr`. `EvaluateInt64` converts that optional integer expression to a 64-bit value.

Other declared workflows are implemented in the `.cpp`: generic specs are analyzed into a kind and symbol name, array specs are converted into semantic shape specs, equivalence sets are accumulated and merged, and subprogram symbols are copied with expression/type remapping.

## Dependencies

- Public includes expose evaluate folding, parser messages/tools, semantic expression analysis, scope, semantics context, symbol, type, LLVM raw streams, and `forward_list`.
- Forward declarations minimize parser type exposure for specific parse-tree nodes used only by declarations.
- The header relies on semantic types such as `ArraySpec`, `EquivalenceSet`, `EquivalenceObject`, `DeclTypeSpec`, `IntrinsicTypeSpec`, `Symbol`, `Scope`, and `SemanticsContext` from included semantic headers.

## Integration points

- Included by `resolve-names.cpp` and directive-resolution code that need shared resolution helpers.
- Bridges parser syntax nodes to semantic data structures: parser names to symbols, parser generic specs to `GenericKind`, parser shape specs to `ArraySpec`, and parser designators to equivalence objects.
- Provides expression-evaluation helpers tied to `SemanticsContext`, so callers get consistent folding and analysis behavior.
- `MapSubprogramToNewSymbols` integrates with scope copying and interface handling where new dummy/result symbols must replace old references.

## Risks

- Because this header includes many semantic and evaluation headers, changes can have broad rebuild impact.
- Template helpers instantiate in every user and depend on `AnalyzeExpr`/`Fold`; diagnostic or folding side effects should be considered when calling them from name-resolution paths.
- `GenericSpecInfo::symbolName()` assumes analysis populated `symbolName_`; callers should only use constructed objects from supported parser nodes.
- `EquivalenceSets::sets()` returns a mutable vector reference, so callers can alter completed sets outside the validation class.
- The forward-declared `SymbolAndTypeMappings` is intentionally opaque here; callers passing it must follow implementation expectations about map contents.

## Test/build signals

- Header compile tests should cover inclusion from translation units that need parser/evaluate/semantic helpers without circular dependency failures.
- Template behavior is exercised by callers that evaluate specification expressions and collapse arguments; tests should include foldable and non-foldable integer expressions.
- API behavior is validated through implementation tests for generic resolution, array spec construction, equivalence diagnostics, and interface symbol copying.
- Include-guard coverage is `FORTRAN_SEMANTICS_RESOLVE_NAMES_UTILS_H_`, while the closing comment currently names `FORTRAN_SEMANTICS_RESOLVE_NAMES_H_`; this is cosmetic but worth noticing during header maintenance.
