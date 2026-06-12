# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/tools.h

## Purpose

`tools.h` gathers common runtime utility declarations and templates for character handling, logical value tests, conformability checking, kind dispatch, integer conversion, shallow copies, descriptor validation, and partial reduction result allocation.

## Important APIs/Data Structures

Important APIs include `TrimTrailingSpaces`, `SaveDefaultCharacter`, `IdentifyValue`, `ToFortranDefaultCharacter`, `IsLogicalElementTrue`, `CheckConformability`, `StoreIntegerAt`, `StoreFloatingPointAt`, `CheckIntegerKind`, `GetInt64`, `GetInt64Safe`, `SetInteger`, `ApplyType`, `ApplyIntegerKind`, `ApplyFloatingPointKind`, `ApplyCharacterKind`, `ApplyLogicalKind`, `GetResultType`, `FindCharacter`, shallow-copy helpers, `EnsureNullTerminated`, descriptor validators, `CopyCharsToDescriptor`, `StoreIntToDescriptor`, `CopyAndPad`, and `CreatePartialReductionResult`.

## Control Flow

Callers use this header to branch from runtime type codes to compile-time templates, validate descriptors and kinds, copy/pad Fortran character values, inspect logical storage bytewise, and create descriptors/results for transformational intrinsics.

## Dependencies

It depends on descriptors, memory/stat/terminator support, common optional and freestanding tools, `CppTypeFor`, standard type traits, strings, maps, and functions.

## Integration Points

This is a foundational header used by I/O, reductions, numeric intrinsics, array constructors, descriptor helpers, and many runtime entry points.

## Risks

Template dispatch must match supported kind availability and reject unsupported REAL/COMPLEX(16) math-dependent operations when quadmath is absent. Reinterpret casts for integer storage assume descriptor element sizes are valid. Character copying must preserve Fortran padding semantics.

## Test/Build Signals

Build signals are broad compilation across runtime sources. Tests should exercise kind dispatch failures, descriptor validation, character padding/truncation, logical truth encoding, conformability diagnostics, and shallow copy paths.
