# Research: sources/llvm-project/flang/lib/Evaluate/intrinsics.cpp

## Purpose

This file defines and validates Flang's supported intrinsic procedures. It is the semantic table and matching engine for generic intrinsic functions, specific intrinsic functions, intrinsic subroutines, legacy aliases, and a few special builtins such as NULL(), C_LOC(), C_DEVLOC(), C_F_POINTER(), and C_F_STRPOINTER(). Its output is a `SpecificCall` with rearranged actual arguments and `characteristics::Procedure` metadata that later semantic checks and folding/lowering can consume.

## Important APIs and Data Structures

- `CategorySet` is a compact `common::EnumSet<TypeCategory, 8>` used to express acceptable intrinsic type categories.
- `KindCode` encodes matching policies for kinds and special semantic categories, including default kinds, same-kind constraints, BOZ typeless arguments, KIND=/DIM= arguments, builtin derived types, atomic kinds, and result-kind derivation.
- `TypePattern` combines a category set, `KindCode`, and optional exact/minimum kind value.
- `Rank` encodes argument and result rank rules, including elemental conformance, scalar/vector/matrix, array/coarray/atom, assumed-rank forwarding, DIM-reduced results, SHAPE-derived results, and REDUCE operation arguments.
- `IntrinsicDummyArgument` describes one dummy argument: keyword, type pattern, rank pattern, optionality, intent, and flags such as NULL allowance, constant inquiry behavior, and KIND defaulting mode.
- `IntrinsicInterface` is the table row format for generic functions and subroutines. Its `Match()` method performs the main argument validation and constructs a `SpecificCall`.
- `SpecificIntrinsicInterface` extends `IntrinsicInterface` with a generic intrinsic name, restricted-specific marker, and `useGenericAndForceResultType` behavior for legacy specific forms.
- `genericIntrinsicFunction`, `specificIntrinsicFunction`, `intrinsicSubroutine`, and `genericAlias` are the core data tables.
- `IntrinsicProcTable::Implementation` owns multimaps from names to table entries, alias resolution, defaults, builtin scope access, probing APIs, and special handlers.

## Control Flow

Configuration starts with `IntrinsicProcTable::Configure()`, which builds an `Implementation` from default type kinds. The implementation constructor indexes generic functions, aliases, specific functions, and subroutines into multimaps. `SupplyBuiltins()` records the `__fortran_builtins` scope for derived intrinsic types and kind constants.

Queries such as `IsIntrinsicFunction()`, `IsIntrinsicSubroutine()`, `IsIntrinsic()`, `IsDualIntrinsic()`, `GetIntrinsicClass()`, and `GetGenericIntrinsicName()` resolve aliases and inspect the indexed tables. Special names are hardcoded for `null`, C binding builtins, and dual function/subroutine intrinsics.

Call resolution goes through `IntrinsicProcTable::Probe()`. It first handles special cases: C pointer/string-pointer subroutines, `random_seed` argument-count diagnostics, C_LOC/C_DEVLOC, NULL(), and the compatibility rewrite of `ALLOCATED(ptr)` to `ASSOCIATED(ptr)` under a language feature. It then probes subroutine tables or function tables. Function probing tries generic interfaces first, then specific interfaces, then optionally retries related generic forms for specific intrinsics that allow result-type forcing.

`IntrinsicInterface::Match()` performs most validation. It maps actual arguments to dummy arguments, enforcing keyword ordering, repeated keyword rejection, MAX/MIN keyword rules, and missing required arguments. It validates NULL pointer/allocatable allowances, assumed-size restrictions, assumed-type forwarding, BOZ literals, procedure actuals, type categories, kind constraints, same-kind/same-type constraints, atomic kinds, and extensible/unlimited polymorphic requirements. It then validates ranks and shape relationships, checks DIM values and optional-DIM warnings, derives result type and result rank, rearranges arguments into dummy order, characterizes dummy arguments, sets intent and procedure attributes, and returns a `SpecificCall`.

Special handlers provide behavior too irregular for the tables. `HandleNull()` characterizes NULL() with pointer or allocatable MOLD= results. `HandleC_F_Pointer()` and `HandleC_F_Strpointer()` validate ISO_C_BINDING argument shapes, pointer requirements, C_PTR/C_CHAR forms, and optional shape/lower/nchars arguments. `HandleC_Loc()` and `HandleC_Devloc()` validate contiguity, zero-size arrays, interoperability, pointer/target constraints, and return builtin C pointer derived types. `ApplySpecificChecks()` adds targeted checks for ALLOCATED, atomic procedures, coarray collectives, IMAGE_STATUS, LOC, and TOKENIZE.

## Dependencies

The file depends heavily on Evaluate and Semantics infrastructure: expression wrappers, folding, shape analysis, type modeling, call characteristics, semantic symbols/scopes, semantic tools, conformance checking, and parser diagnostics. It uses `common::IntrinsicTypeDefaultKinds`, `FoldingContext`, `ActualArguments`, `SpecificCall`, `DynamicType`, `characteristics::*`, and builtin-derived-type helpers from the `semantics` layer. LLVM support is used for `raw_ostream` and container helpers.

## Integration Points

The public integration surface is `IntrinsicProcTable`. Semantic analysis calls it to classify intrinsic names and probe procedure references. The returned `SpecificCall` carries normalized arguments and procedure characteristics used by later call checking, folding, and lowering. The tables encode Fortran standard intrinsic interfaces plus extension behavior, so changes here affect diagnostics, overload resolution, result typing, purity/elemental attributes, intrinsic-module builtins, and feature-gated compatibility paths.

Builtin scope integration is required for `__builtin_team_type`, `__builtin_c_ptr`, `__builtin_c_devptr`, atomic kind constants, IEEE/event/team derived types, and other module-defined intrinsic types. Shape and folding integration is required for constant DIM/KIND/SHAPE validation and compile-time diagnostics.

## Risks

The table-driven design is compact but fragile: a wrong `KindCode`, `Rank`, optionality, or flag can silently change overload selection or diagnostics for many calls. Multiple table entries for the same name rely on ordering and buffered diagnostics, so adding an entry can alter which error users see. Special handlers duplicate parts of generic call checking, increasing the risk of drift with `check-call.cpp` and other semantic rules.

Kind handling is especially sensitive for BOZ literals, default KIND behavior, same-type character length rules, atomics, and legacy specific intrinsics that force result types. Rank handling is also high risk around assumed-rank, assumed-size, DIM-dependent results, conformability, and shape-derived ranks. Builtin scope failures call `common::die()`, so missing builtin symbols are fatal internal errors rather than recoverable diagnostics.

## Test and Build Signals

Useful test signals include semantic tests for every changed intrinsic table entry, especially keyword argument ordering, missing/repeated arguments, result type and rank, DIM diagnostics, BOZ acceptance, NULL() acceptance, assumed-rank/type forwarding, and feature-gated extension warnings. Special-case handlers need ISO_C_BINDING tests for C_F_POINTER, C_F_STRPOINTER, C_LOC, and C_DEVLOC, including bad rank, bad kind, non-contiguous, zero-size, and optional argument cases.

Build signals are normal Flang C++ compilation plus any tests that instantiate `IntrinsicProcTable::Probe()` through semantic analysis. Since this file is large and table-heavy, compile errors often appear as initializer shape/type mismatches, while behavioral regressions usually appear in Fortran semantic diagnostics or intrinsic folding tests rather than unit-level C++ failures.
