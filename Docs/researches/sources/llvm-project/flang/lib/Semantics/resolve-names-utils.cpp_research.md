# Research: sources/llvm-project/flang/lib/Semantics/resolve-names-utils.cpp

## Purpose

This file implements shared utilities used by Flang name resolution. It binds parser names to symbols, analyzes generic specifications and array/coarray shape syntax, validates and merges equivalence sets, maps symbols and type expressions when copying subprogram interface symbols, and supports mangling/operator classification helpers declared in the companion header.

## Important APIs/data structures

- `Resolve(const parser::Name &, Symbol *)` and `Resolve(const parser::Name &, Symbol &)` attach a semantic `Symbol` to a parser `Name` when the name is not already resolved.
- `WithSeverity` copies parser fixed text with a different diagnostic severity.
- `IsIntrinsicOperator` and `IsLogicalConstant` consult language-feature spelling tables for operator/logical-token recognition.
- `GenericSpecInfo` analyzes `parser::DefinedOpName` and `parser::GenericSpec`, producing a `GenericKind`, optional parser name, and symbol name; `Resolve(Symbol *)` also updates `GenericDetails` and parser-name binding.
- `MapIntrinsicOperator` maps parser intrinsic operator enum values to `GenericKind` values for numeric, logical, relational, concatenation, and power/operator categories.
- `ArraySpecAnalyzer` converts parser array/coarray specs into semantic `ArraySpec` entries containing explicit, assumed-shape, implied, deferred, and assumed-rank `ShapeSpec`s.
- `EquivalenceSets` validates designators in `EQUIVALENCE`, checks type compatibility and standard-extension warnings, normalizes whole explicit-shape arrays to first elements, merges overlapping sets, and propagates implicit `SAVE` attributes.
- `SymbolAndTypeMappings` records old-to-new symbol and declaration-type mappings for interface copying.
- `SymbolMapper` traverses evaluation expressions and symbol details to remap `SymbolRef`s, bounds, type parameters, shapes, procedure interfaces, host associations, and copied interface symbols.
- `MapSubprogramToNewSymbols` duplicates dummy arguments and function results into a new subprogram scope and remaps expressions/types to the new symbols.

## Control flow

Generic-spec analysis uses `common::visit` over parser variants. It sets the symbol name from source spelling, classifies names, defined operators, assignment, and defined I/O cases, and later resolves parser names to a target symbol if one exists.

Array/coarray analysis constructs a fresh `ArraySpecAnalyzer`, visits parser spec variants, and appends semantic shape specs. Bounds are analyzed with `AnalyzeExpr`, converted to subscript integer where possible, and folded through the context folding machinery. Missing lower bounds default to `1`.

Equivalence processing is incremental. `AddToSet` checks a parser designator, stores the current object symbol/subscripts/substring start, checks compatibility with the first set member, records the object, and propagates `SAVE`. `FinishSet` detects overlap with previous sets via `objectToSet_`, creates or merges target sets, and clears the current set. Object validation rejects derived-type components, coindexed objects, array sections, vector subscripts, nonconstant subscripts, nonconstant substring bounds, and zero-length substrings.

Subprogram mapping starts in `MapSubprogramToNewSymbols`. It seeds the old-to-new subprogram mapping, copies dummy arguments and results with `SymbolMapper::CopySymbol`, then walks all new-scope symbols and remaps contained expressions and type references. Interface subprogram symbols get special recursive copying with a new subprogram scope; parameterized character and derived types are recreated in the new scope when their expressions need remapping.

## Dependencies

- Parser dependencies include char blocks, parse tree variants, names, generic specs, array/coarray specs, designators, data refs, expressions, and parser tools.
- Evaluation dependencies include expression analysis, folding, traversal, type conversion, integer unwrapping, symbol collection through expressions, and constant integer conversion.
- Semantic dependencies include `SemanticsContext`, `Scope`, `Symbol`, symbol details, type specs, attributes, equivalence objects/sets, expression analysis, semantic tools, and type compatibility utilities.
- Common dependencies include visitor composition, indirection handling, feature flags, Fortran operator categories, and crash/check macros.

## Integration points

- Used by broader name resolution to avoid duplicating generic-spec, array-shape, coarray-shape, and equivalence-set logic.
- Provides the low-level `Resolve` helper used by directive resolution and generic name handling to attach symbols to parser names.
- Produces `ArraySpec` and `ShapeSpec` values consumed by symbol details and later semantic checks/lowering.
- Maintains `EquivalenceSet` structures and implicit `SAVE` propagation that other semantic code can query through symbol/equivalence utilities.
- `MapSubprogramToNewSymbols` supports interface-related symbol cloning, ensuring dummy argument/result symbols and expression references point at copied symbols in a new scope.

## Risks

- `Resolve` refuses to overwrite an existing parser name binding. If a caller expects rebinding, it must handle that explicitly elsewhere.
- Array-bound analysis accepts absent or unanalyzable expressions by storing non-explicit bounds; downstream consumers must be robust to missing folded bounds.
- Equivalence compatibility mirrors detailed Fortran constraints and extension warnings. Type sequence checks recurse through derived-type components and can be affected by allocatable/pointer and parameterized-type behavior.
- Whole-array equivalence normalization depends on explicit lower bounds being foldable to integers; otherwise it falls back for error recovery and may reduce later overlap precision.
- `SymbolMapper` mutates symbol references inside evaluation expressions using traversal and `const_cast` on `SymbolRef`. Incorrect mappings could leave interface copies referring to old-scope symbols.
- Recursive interface copying must avoid duplicate insertion and preserve procedure flags, dummy status, default ignore-TKR state, result handling, and parameterized type instantiation.

## Test/build signals

- Array/coarray tests should cover explicit, assumed-shape, implied-shape, deferred-shape, assumed-rank, assumed-size, explicit coshape, and deferred coshape specs with foldable and non-foldable bounds.
- Generic tests should cover defined operators, intrinsic operators, assignment, defined I/O generic specs, and parser-name symbol resolution.
- Equivalence tests should cover illegal components/coindexed objects/sections/vector subscripts/nonconstant bounds, zero-length substrings, protected attribute conflicts, type compatibility diagnostics, overlapping set merges, whole-array lower-bound handling, and `SAVE` propagation.
- Interface-copy tests should cover dummy arguments, alternate returns, function results, character length expressions, parameterized derived types, host associations, procedure interfaces, and nested interface symbols.
- Build signals include successful compilation with evaluation traversal and semantic type APIs, since this file heavily couples name resolution to expression folding and symbol detail variants.
