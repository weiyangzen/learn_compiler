# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_value.cpp

## Purpose

`ubsan_value.cpp` decodes the typed runtime values passed from instrumented code to UBSan handlers.

## Important APIs and Data Structures

It implements `getObjCClassName()`, `Value::getSIntValue()`, `Value::getUIntValue()`, `Value::getPositiveIntValue()`, and `Value::getFloatValue()`.

## Control Flow

Handlers construct `Value` from a `TypeDescriptor` and `ValueHandle`. Decoding either uses inline bits from the handle or dereferences an out-of-line value for wider integers/floats. Apple builds lazily look up Objective-C `object_getClassName()` without creating a hard ObjC runtime dependency.

## Dependencies

It depends on `ubsan_value.h`, sanitizer libc/mutex helpers, platform macros, and Apple `dlopen`/`dlsym` when Objective-C class names are available.

## Integration Points

Diagnostics use these decoders to print operand values for overflow, shift, conversion, invalid-value, and ObjC-cast reports.

## Risks

Integer sign extension must honor original bit counts, including `_BitInt`. Endianness affects inline float decoding. Out-of-line handles must be valid pointers to the expected representation. Builds without `__int128` cannot decode 128-bit values.

## Test and Build Signals

Runtime signals include diagnostics printing correct signed, unsigned, floating-point, `_BitInt`, and ObjC class values across endian and word-size variants.
