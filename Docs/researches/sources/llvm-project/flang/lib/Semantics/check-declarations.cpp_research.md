# Research: sources/llvm-project/flang/lib/Semantics/check-declarations.cpp

## Purpose

`check-declarations.cpp` implements Flang's post-name-resolution static declaration validation. It walks the global semantic scope tree and validates symbols, scopes, common blocks, equivalence sets, derived types, procedure interfaces, generics, `BIND(C)` interoperability, CUDA attributes, defined operators/assignment, defined I/O procedures, and global/procedure assembly name collisions.

The external entry point is `CheckDeclarations(SemanticsContext &)`, which constructs a `CheckHelper` and calls `Check()` on the global scope.

## Important APIs and Data Structures

- `CheckHelper` is the main stateful checker. It owns the semantic context, folding context, contextual messages, current scope, current innermost symbol, procedure-characterization cache, and maps used to detect duplicate module procedure, global, external, and assembly names.
- `DistinguishabilityHelper` collects generic names and their specific procedures, then compares procedure characteristics for ambiguity.
- `SubprogramMatchHelper` validates module subprogram definitions against corresponding separate module procedure interface bodies.
- `characteristics::Procedure`, `FunctionResult`, `DummyArgument`, `DummyDataObject`, and `DummyProcedure` are used to reason about callable interfaces after semantic characterization.
- Symbol details drive dispatch: `ObjectEntityDetails`, `ProcEntityDetails`, `SubprogramDetails`, `DerivedTypeDetails`, `GenericDetails`, `HostAssocDetails`, `ProcBindingDetails`, `CommonBlockDetails`, and `UseDetails`.
- Semantic helpers from `tools.h`, `type.h`, `definable.h`, and `pointer-assignment.h` provide classification, type traversal, finalization checks, definability checks, association resolution, and pointer-assignment validation.

## Control Flow

`CheckDeclarations()` starts `CheckHelper::Check()`, which enters `Check(const Scope &)`. Scope checking records the active scope and innermost owning symbol, validates equivalence sets, checks every symbol in the scope, checks submodule symbols and common blocks, recurses into children, enforces single-main-program and block-data rules, warns on benign name clashes, and finally checks generic operators/assignment visible in that scope.

`Check(const Symbol &)` is the central symbol dispatcher. It skips known use errors, warns for long names, sets message location, derives type information, then dispatches on symbol detail type. After detail-specific checks, it applies common attribute checks such as `VOLATILE`, `BIND_C`, explicit `SAVE`, `CONTIGUOUS`, global name collision, assembly name collision, `ASYNCHRONOUS`, dummy-only attributes, `PROTECTED`, `POINTER`, PURE-context restrictions, assumed type parameters, assumed-length character function restrictions, dummy/result validity, automatic object placement, and procedure array/allocatable restrictions.

Object checking validates type, array specs, conflicting attributes, rank/corank limits, assumed type, missing finals, coarray rules, INTENT(OUT) restrictions, PURE dummy/result restrictions, `IGNORE_TKR`, elemental dummy/result rules, initialization restrictions, block-data restrictions, pure local finalization hazards, Cray pointees, coarray potential components, CUDA data attributes, and vector-type shape limitations.

Procedure and subprogram checking validates procedure entities, procedure pointer initialization, dummy procedure restrictions, type-bound pass arguments, type-bound override compatibility, subprogram characteristics, ENTRY compatibility, statement functions, elemental restrictions, interfaces, external declarations, module procedure definitions, CUDA subprogram attributes, launch bounds, and internal procedures in CUDA device contexts.

Derived type checking validates forward references, abstract/extensible constraints, parent requirements, abstract-deferred binding completion, coarray/event/lock inheritance constraints, intrinsic type-name clashes, final subroutine signatures, and distinguishability of finals.

Generic checking validates specific procedure eligibility, explicit interface availability, generic-vs-intrinsic function/subroutine consistency, defined I/O signatures, defined operator/assignment shape, and distinguishability across local, inherited, and use-associated specifics.

`BIND(C)` checking first validates binding labels and mutually exclusive attributes, then delegates to interoperability reason builders for objects, derived types, procedures, and function results. Fatal interoperability messages are annexed into the context and mark symbols erroneous.

## Dependencies

This file depends heavily on Flang semantic and evaluate layers:

- Local semantics headers: `check-declarations.h`, `definable.h`, `pointer-assignment.h`.
- Evaluate APIs: expression checking, folding, tools, characteristics, dynamic type, intrinsic lookup, constant shape/extents, and procedure characterization.
- Parser APIs: source locations, character classification, and diagnostics.
- Semantics APIs: scopes, symbols, attributes, types, tools, language-feature policy, message handling, and construct/module lookup.
- Standard library containers: `map`, `string`, and algorithms.

## Integration Points

- Called through the public `CheckDeclarations(SemanticsContext &)` declaration after earlier semantic phases have built symbols, scopes, typed expressions, procedure characteristics, and construct/scope associations.
- Writes diagnostics through `SemanticsContext`, `ContextualMessages`, and `parser::Messages`; many diagnostics attach declarations or causal messages.
- Uses `SemanticsContext::languageFeatures()` and `ShouldWarn()` to choose between hard errors, portability warnings, and enabled extensions.
- Uses `Procedure::Characterize()` and caches results so later checks share the same callable interface model.
- Updates semantic error state with `context_.SetError(symbol)` when later phases should not trust a symbol.
- Coordinates with lowering/codegen indirectly by preventing global name and assembly-name collisions that could otherwise surface later.

## Risks

- The file is a high-blast-radius semantic gate: small changes can alter diagnostics, module file behavior, or legality of large Fortran feature areas.
- Many checks depend on previous phases having populated typed expressions, details, binding names, scopes, and procedure characteristics; missing upstream data may suppress or misplace diagnostics.
- Warning/error behavior is feature-gated and module-file sensitive, so tests need to account for language-feature options and `.mod` reuse.
- Interoperability checks use recursion guards (`examinedByWhyNotInteroperable_`); changes can accidentally suppress recursive diagnostics or create cycles.
- Generic distinguishability has intentionally nuanced warning behavior for optional/unlimited-polymorphic arguments and use association; tightening it may break accepted real-world code.
- CUDA, OpenACC-related symbol attributes, Cray pointers, statement functions, and defined I/O are extension-heavy areas where standard and compatibility behavior differ.

## Test/Build Signals

- Build signal: this file exercises many declarations from semantic, evaluate, parser, and common headers, so C++ compile failures often reveal API drift in symbol details, characteristics, type categories, attributes, or diagnostics.
- Semantic test signal: good coverage should include declaration diagnostics for arrays, coarrays, COMMON/EQUIVALENCE, pure/elemental procedures, derived type finalization, type-bound procedures, generic distinguishability, `BIND(C)`, defined operators/assignment, defined I/O, module subprogram interface matching, CUDA attributes, and global name conflicts.
- Diagnostic regression signal: tests should check source locations and attached notes because many paths use `SayWithDeclaration()`, `AttachDeclaration()`, and annexed `parser::Messages`.
- Feature-gate signal: tests should run both strict and extension-enabled modes for portability warnings such as long names, real DO controls elsewhere, intrinsic specifics, relaxed pure dummy arguments, `CONTIGUOUS`, CUDA warnings, and non-`BIND(C)` interoperability.
