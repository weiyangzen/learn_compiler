# Research: sources/llvm-project/flang/lib/Semantics/check-call.h

## Purpose

Declares Flang semantic entry points for validating procedure references, actual/dummy argument association, and a few target-specific intrinsic checks. This header is the public contract used by semantic expression resolution and call resolution code when a parsed or evaluated procedure call has already been characterized as an `evaluate::characteristics::Procedure`.

## Important APIs/data structures

- `CheckArguments(...)` is the main call-validation API. It accepts procedure characteristics, mutable `evaluate::ActualArguments`, `SemanticsContext`, current `Scope`, implicit-interface handling flags, and an optional `evaluate::SpecificIntrinsic`.
- `CheckExplicitInterface(...)` returns a `parser::Messages` buffer instead of directly returning success. It is used when callers need diagnostics from explicit interface checking without immediately appending them.
- `CheckInterfaceForGeneric(...)` validates actuals against a candidate procedure for generic-interface resolution.
- `CheckPPCIntrinsic(...)`, `CheckWindowsIntrinsic(...)`, and `CheckArgumentIsConstantExprInRange(...)` expose special intrinsic validation helpers.
- Forward declarations intentionally keep consumers from depending on full definitions of `evaluate::FoldingContext`, `characteristics::Procedure`, and `Scope`.

## Control flow

The header has no executable control flow, but its API shape separates three call-checking modes: full call checking (`CheckArguments`), explicit-interface-only checking (`CheckExplicitInterface`), and generic-candidate filtering (`CheckInterfaceForGeneric`). Target-specific helpers are independent side paths called after intrinsic resolution has selected a known symbol or specific intrinsic.

## Dependencies

The header depends directly on `flang/Evaluate/call.h` for `ActualArguments` and intrinsic call data, and `flang/Parser/message.h` for diagnostics. It also relies on semantic declarations from the surrounding namespace, especially `SemanticsContext`, `Scope`, and `Symbol`.

## Integration points

This file integrates semantic call checking with expression evaluation by accepting mutable actual arguments. Implementations can rewrite actual expressions during checking, for example for allowed conversions. It also integrates with generic resolution because `CheckInterfaceForGeneric` must be usable as a predicate that rejects incompatible candidates without emitting final user-facing diagnostics from the main call site.

## Risks

The booleans in the main APIs are semantically dense: `treatingExternalAsImplicit`, `ignoreImplicitVsExplicit`, `allowActualArgumentConversions`, and `extentErrors` alter diagnostic severity and standard-extension behavior. Callers must pass the correct combination for implicit external procedures, generic resolution, and final checked calls or diagnostics can be too strict, too permissive, or duplicated.

## Test/build signals

Build signals are C++ compile-time linkage against the implementation in `check-call.cpp`. Behavioral tests should exercise explicit and implicit interfaces, keyword rearrangement, generic resolution rejection, PPC constant-range intrinsics, Windows warnings, and specific intrinsic post-checks.
