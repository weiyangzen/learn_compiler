# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_value.h

## Purpose

`ubsan_value.h` defines the metadata and value representation shared between Clang-generated UBSan calls and runtime handlers.

## Important APIs and Data Structures

Important types are `SIntMax`, `UIntMax`, `FloatMax`, `SourceLocation`, `TypeDescriptor`, `ValueHandle`, and `Value`. Key methods include source-location `acquire()`, type queries for integer/float/_BitInt, integer bit-count helpers, and value decoders declared on `Value`.

## Control Flow

Clang emits `SourceLocation` and `TypeDescriptor` constants. Runtime handlers receive those constants plus `ValueHandle`s, acquire locations for deduplication, inspect type descriptors, and decode runtime values for diagnostics.

## Dependencies

It depends on sanitizer atomic/common definitions and compiler support for optional 128-bit integer aliases.

## Integration Points

This is the core ABI data model used by every UBSan handler declaration and implementation.

## Risks

Field layout is ABI-sensitive. `SourceLocation::acquire()` mutates column atomically to mark a location disabled. `_BitInt` stores extra bit-count data after the type name for signed cases, so consumers must preserve exact layout.

## Test and Build Signals

Build signals are handler metadata compiling across architectures. Runtime signals include correct report deduplication and accurate value formatting for inline and out-of-line integer/floating-point types.
