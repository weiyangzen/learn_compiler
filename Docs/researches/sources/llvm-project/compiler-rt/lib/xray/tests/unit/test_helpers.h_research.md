# Research: sources/llvm-project/compiler-rt/lib/xray/tests/unit/test_helpers.h

## Purpose

`test_helpers.h` declares XRay unit-test formatting helpers and lightweight trace/container aliases used in assertions.

## Important APIs and Data Structures

It declares `PrintTo()` overloads for `RecordTypes`, `XRayRecord`, and `Trace`, defines `Trace`/array helper types, and provides a templated `PrintTo(const Array<T>&, std::ostream *)`.

## Control Flow

Tests include this header so GoogleTest can discover printers through argument-dependent lookup when comparing XRay records, traces, and segmented arrays.

## Dependencies

It depends on XRay record and segmented-array headers plus GoogleTest-compatible stream printing.

## Integration Points

The helper is shared by FDR, profile, segmented-array, and related unit tests for readable diagnostics.

## Risks

Template printers must avoid mutating containers while iterating. Declarations must stay synchronized with definitions in `test_helpers.cpp`.

## Test and Build Signals

Build signals are all unit tests compiling with the helper. Test signals are improved diagnostics for failing record/array assertions.
