# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_handlers_cxx.h

## Purpose

`ubsan_handlers_cxx.h` declares the C++ dynamic type cache miss metadata and handler entry points.

## Important APIs and Data Structures

It defines `DynamicTypeCacheMissData` with source location, expected type descriptor, type-info pointer, and hash, plus recoverable and abort `__ubsan_handle_dynamic_type_cache_miss*` declarations.

## Control Flow

C++ vptr instrumentation passes a `DynamicTypeCacheMissData` record and object pointer when the inline cache does not prove type compatibility; the runtime handler performs the slower ABI-specific check.

## Dependencies

The header depends on `ubsan_value.h`, sanitizer interface attributes, and metadata emitted by Clang's vptr sanitizer.

## Integration Points

It is included by the C++ UBSan implementation and is part of the exported runtime ABI listed in `ubsan_interface.inc`.

## Risks

The metadata layout and symbol names are ABI-sensitive. Hash semantics must match the compiler-emitted cache probes and `ubsan_type_hash` implementation.

## Test and Build Signals

Build signals are generated vptr instrumentation linking against these declarations. Runtime signals are dynamic type cache misses resolving to either cache updates or vptr diagnostics.
