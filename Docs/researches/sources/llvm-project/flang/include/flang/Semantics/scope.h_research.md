# Research: sources/llvm-project/flang/include/flang/Semantics/scope.h

## Purpose
Defines `Scope`, the semantic container for symbols, child scopes, common blocks, equivalence sets, derived type instances, imports, and source ranges. It is a central ownership and lookup abstraction for Flang semantics.

## Important APIs/Data Structures
`Scope::Kind` classifies global, module, subprogram, derived type, block, construct, OpenACC, implied-do, and clause scopes. `EquivalenceObject`, `EquivalenceSet`, and `PreservedUseStmt` support storage association and debug info. Main APIs include `MakeScope`, `try_emplace`, `FindSymbol`, `FindComponent`, common-block methods, type factory methods, import controls, PDT instantiation hooks, and runtime type description accessors.

## Control Flow
Scopes form a parent/child tree. Symbol creation flows through `MakeSymbol` and `try_emplace`; lookup checks local maps and visible host/import rules; type creation interns `DeclTypeSpec` entries in `declTypeSpecs_`; derived-type instantiation updates specialized scopes.

## Dependencies
Depends on semantic attributes, symbols, parser messages/provenance, Fortran support enums, and static `Symbols<1024>` storage for symbol lifetime.

## Integration Points
`SemanticsContext` owns the global and intrinsic-module scopes. `Symbol` points back to its owner scope and optional introduced scope. Type, module, common block, OpenMP/OpenACC, and lowering metadata all pass through this object.

## Risks
Lifetime is intentionally arena-like: symbols are never deleted and pointers must remain stable. Lookup/import behavior is specification-sensitive. Derived-type instantiation comments warn that new members may need copy support.

## Test/Build Signals
Broad semantic tests exercise scope lookup, host/use association, imports, common blocks, derived types/PDTs, submodules, and source scope indexing. Build failures arise if `Symbol` or type APIs drift.
