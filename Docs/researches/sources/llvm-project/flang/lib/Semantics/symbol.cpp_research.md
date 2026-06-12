# Research: sources/llvm-project/flang/lib/Semantics/symbol.cpp

## Purpose

`symbol.cpp` implements behavior for Flang semantic symbols and their detail variants. It handles mutation rules, type/bind-name accessors, procedure/module details, generic interface details, derived-type metadata, finalizer lookup, OpenACC/OpenMP/CUDA debug output, symbol printing, stable unparse-symbol dumping, and symbol ordering for storage layout.

This file is the semantic data-model companion to `scope.cpp`: scopes own symbols, and symbols own typed detail records that later passes inspect and mutate.

## Important APIs/Data Structures

- Detail mutation:
  - `Symbol::set_details()` and `Symbol::CanReplaceDetails()`
  - `Symbol::ReplaceName()`
  - `Symbol::SetType()`
  - `EntityDetails::set_type()` and `ReplaceType()`
  - `ObjectEntityDetails::set_shape()` / `set_coshape()`
  - `ProcEntityDetails`, `AssocEntityDetails`, `TypeParamDetails` setters
- Binding/name APIs:
  - `Symbol::GetBindName()`, `SetBindName()`, `GetIsExplicitBindName()`, `SetIsExplicitBindName()`, `SetIsCDefined()`
- Symbol classification helpers:
  - `Symbol::IsFuncResult()`
  - `Symbol::GetShape()`
  - `Symbol::IsObjectArray()`
  - `Symbol::IsSubprogram()`
  - `Symbol::IsFromModFile()`
- Generic details:
  - `GenericDetails::AddSpecificProc()`, `set_specific()`, `set_derivedType()`, `AddUse()`, `CheckSpecific()`, and `CopyFrom()`
  - `GenericKind::IsIntrinsicOperator()`, `IsOperator()`, `ToString()`, `AsFortran()`, and `Is()`
- Derived type details:
  - `DerivedTypeDetails::add_component()`
  - `GetParentComponent()`
  - `GetFinalForRank()`
  - original kind parameter tracking
- Dumping:
  - `operator<<` overloads for details, symbols, flags, OpenACC routine info, OpenMP declarative state, and scope-qualified unparse dumping via `DumpForUnparse()`.
- Ordering:
  - `SymbolOffsetCompare` sorts symbols by common block/source/offset/size for storage association handling.

Important data structures include `Symbol`, `Details` variant alternatives, `Attrs`, `Symbol::Flags`, `SourceName`, `DeclTypeSpec`, `ArraySpec`, `SubprogramDetails`, `ModuleDetails`, `GenericDetails`, `DerivedTypeDetails`, `CommonBlockDetails`, `NamelistDetails`, `UseDetails`, `HostAssocDetails`, `ProcBindingDetails`, `ObjectEntityDetails`, and `ProcEntityDetails`.

## Control Flow

Mutation flow:

1. Callers create or find a `Symbol` in a `Scope`.
2. A symbol often starts with `UnknownDetails`.
3. `set_details()` accepts replacement only if `CanReplaceDetails()` allows it.
4. Allowed replacements include unknown-to-anything, entity-to-object/procedure, forward-referenced derived type completion, certain use/host/user-reduction/mapper updates, and external dummy procedure/interface refinement.

Printing flow:

1. `operator<<(Symbol)` prints name, attrs, flags, layout info, and detail variant.
2. `operator<<(Details)` dispatches through all detail alternatives and prints variant-specific fields.
3. `DumpForUnparse()` emits a stable qualified name plus optional definition details for symbol-aware unparse tests.

Derived-type flow:

1. Components are added in declaration order, with parent component required to be first.
2. Parent type lookup follows the parent component's object type.
3. Finalizer selection checks final subprogram dummy arguments against rank, assumed-rank, or elemental procedure properties.

## Dependencies

- Semantic headers: `symbol.h`, `scope.h`, `semantics.h`, `tools.h`.
- Evaluation expressions for initialization and type printing.
- Common idioms/visitors and LLVM raw streams.
- OpenMP clause name utilities through included symbol declarations.

## Integration Points

- `scope.cpp` stores symbols and uses symbol details for submodule/common/type lookup.
- `semantics.cpp` dumps symbols, tracks symbol use/definition, and checks common blocks.
- `runtime-type-info.cpp` creates compiler symbols, sets details, marks flags, queries bindings/finals, and depends on stable detail semantics.
- `tools.cpp` performs most high-level symbol classification through details and helper APIs implemented here.
- `rewrite-parse-tree.cpp` inspects symbol details to disambiguate parse forms.

## Risks

- `CanReplaceDetails()` is a central invariant. Overly permissive replacement can hide semantic conflicts; overly strict replacement can reject valid forward/interface refinements.
- `GetBindName()`/`SetBindName()` use compile-time detection of `WithBindName`; calling setters on unsupported detail variants deliberately dies.
- Dump format is used by tests and debugging. Seemingly cosmetic changes can affect symbol-unparse or dump-based tests.
- `DerivedTypeDetails::GetFinalForRank()` assumes final subprograms have already been declaration-checked enough to inspect dummy arguments safely.
- `SymbolOffsetCompare` has nuanced common-block behavior; changing ordering can alter storage association grouping and diagnostics.

## Test/Build Signals

- Build signals include variant additions to `Details` that require dump/replacement handling here.
- Semantic tests should cover forward derived types, generic specifics, use/host association, BIND(C) names, procedure pointer initialization, type-bound procedures, finalizers by rank, OpenACC routine info, CUDA attrs, OpenMP flags, and symbol dumps.
- Storage/equivalence tests can reveal regressions in `SymbolOffsetCompare`.
