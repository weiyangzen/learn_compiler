# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_handlers.h

## Purpose

`ubsan_handlers.h` declares the metadata records and C ABI handler entry points emitted by Clang UBSan instrumentation.

## Important APIs and Data Structures

Important data structures include `TypeMismatchData`, `AlignmentAssumptionData`, `OverflowData`, `ShiftOutOfBoundsData`, `OutOfBoundsData`, `UnreachableData`, `VLABoundData`, `FloatCastOverflowData`, `InvalidValueData`, `ImplicitConversionData`, `InvalidBuiltinData`, `InvalidObjCCast`, nullability records, `PointerOverflowData`, `CFICheckFailData`, and `FunctionTypeMismatchData`. `RECOVERABLE` and `UNRECOVERABLE` macros declare normal and abort handler variants.

## Control Flow

Instrumented code passes a pointer to compiler-emitted constant metadata plus runtime values to a matching `__ubsan_handle_*` function. Recoverable checks may return; abort/unrecoverable variants are marked `NORETURN`.

## Dependencies

The header depends on `ubsan_value.h`, sanitizer interface attributes, and enum values that must match Clang code generation enums.

## Integration Points

This is the ABI contract between Clang CodeGen and the UBSan runtime implementation in `ubsan_handlers.cpp` and `ubsan_handlers_cxx.cpp`.

## Risks

Layout, enum values, names, and linkage are ABI-critical. Comments note several enums must stay synchronized with Clang sources. Removing legacy structures can break objects compiled by older compilers.

## Test and Build Signals

Build signals are Clang-generated calls resolving to the declared symbols. Runtime tests should cover recoverable/abort forms and metadata decoding for each sanitizer check.
