# Research: sources/llvm-project/flang/lib/Semantics/scope.cpp

## Purpose

`scope.cpp` implements Flang semantic scope storage and lookup behavior. It manages nested scopes, symbols, common blocks, imported names, submodules, declaration type specs, source ranges, equivalence sets, Cray pointers, and derived-type hierarchy queries.

The file is foundational for name resolution and all later semantic passes: scopes own symbols, preserve type objects, define visibility/import rules, and map source ranges back to scope instances through `SemanticsContext`.

## Important APIs/Data Structures

- `Scope::MakeScope(Kind, Symbol *)`: creates a child scope with the same `SemanticsContext`.
- `Scope::find()`, `erase()`, `FindSymbol()`, `FindComponent()`, and `Contains()`: basic symbol and containment lookup.
- `Scope::CopySymbol()`: clones a symbol's attributes, flags, and details into this scope when no same-name symbol exists.
- Common block APIs: `MakeCommonBlock()`, `FindCommonBlock()`, `FindCommonBlockUse()`, `FindCommonBlockInVisibleScopes()`, and `AddCommonBlockUse()`.
- Submodule APIs: `AddSubmodule()` and `FindSubmodule()`.
- Type APIs: `FindType()`, `MakeNumericType()`, `MakeLogicalType()`, `MakeCharacterType()`, `MakeDerivedType()`, `MakeTypeStarType()`, `MakeClassStarType()`, `GetType(const SomeExpr &)`, and `FindInstantiatedDerivedType()`.
- Import APIs: `GetImportKind()`, `SetImportKind()`, `add_importName()`, and `CanImport()`.
- Source mapping: `AddSourceRange()` updates both the scope and `SemanticsContext` scope index.
- Derived type helpers: `IsParameterizedDerivedType()`, `IsDerivedTypeWithLengthParameter()`, `IsDerivedTypeWithKindParameter()`, `GetDerivedTypeParent()`, `GetDerivedTypeBase()`, and `InstantiateDerivedTypes()`.
- `EquivalenceObject` comparison and `AsFortran()` support equivalence-set storage/debugging.

Key data structures include `Scope`, `Symbol`, `SourceName`, `DeclTypeSpec`, `DerivedTypeSpec`, `ArraySpec`, `EquivalenceSet`, `common::Reference`, and `parser::CharBlock`.

## Control Flow

Lookup control flow:

1. `FindSymbol()` checks the local symbol map.
2. For submodules, it follows the parent module recorded in `ModuleDetails`.
3. Otherwise, if `CanImport(name)` allows host association/import, it recurses to the parent scope.
4. If none applies, lookup fails.

Type creation flow:

1. Lengthless intrinsic/logical/type-star/class-star specs are deduplicated with `FindType()` and stored in the relevant scope.
2. Character and derived type specs are appended because they can contain length/parameter state.
3. `GetType(SomeExpr)` converts an evaluated dynamic type into a semantic `DeclTypeSpec`, creating suitable type specs on demand.

Source range flow:

1. `AddSourceRange()` ignores empty and compiler temp ranges.
2. It finds the cooked source containing the range.
3. It walks parent scopes, extending source ranges while they remain in the same cooked source.
4. It updates `SemanticsContext`'s scope index whenever a range is first set or extended.
5. It stops at submodule boundaries because submodules are child scopes without nested source ranges.

## Dependencies

- Public scope/symbol/type declarations from `flang/Semantics`.
- Parser cooked-source and character utilities for source-range management.
- `SemanticsContext` for scope-index updates, temp-name checks, and source ownership.
- LLVM raw streams for debug printing.

## Integration Points

- Name resolution populates scopes and symbols through these APIs.
- `semantics.cpp` uses scope ranges to map diagnostics and source positions back to semantic scopes.
- `runtime-type-info.cpp` creates compiler-generated type specs and symbols in scopes and calls `InstantiateDerivedTypes()`.
- `tools.cpp` depends heavily on scope hierarchy, module containment, accessibility, import behavior, and derived-type parent traversal.
- `symbol.cpp` relies on scopes for ownership, parent-component queries, and unique symbol dumping.

## Risks

- `AddSourceRange()` assumes a scope's source range stays within one cooked source; mixing ranges from different files intentionally crashes with an explanatory `die()`.
- Import behavior is encoded in `CanImport()` and `SetImportKind()`; incorrect defaults can change host association semantics, especially interface bodies.
- `FindSymbol()` has special submodule behavior. Reordering host/import lookup can affect submodule parent visibility.
- Type-spec storage is by object lifetime in scopes. Returning references to specs requires scopes to outlive all uses.
- `FindComponent()` recursively searches parent derived types, so derived-type parent setup must be complete before component lookup.

## Test/Build Signals

- Build signals include mismatches with declarations in `scope.h` and semantic type APIs.
- Semantic tests should cover IMPORT variants, host association, submodules, common block visibility, derived-type inheritance, parameterized derived types, type-star/class-star expressions, and source-scope diagnostic mapping.
- Debug signal: symbol/scope dump output changes when scope ownership, source ranges, or type storage behavior changes.
