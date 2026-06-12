# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/rtl/tsan_mop.cpp

## Purpose
This file tests TSan memory-operation reporting for simple reads/writes, racing accesses, offsets, dead threads, vptr races, and report location details.

## Important APIs/data structures
It uses `ThreadSanitizer` gtest fixture, `ScopedThread`, `MemLoc`, `UserMutex`, expected report macros from test utilities, and TSan interface APIs including `__tsan_read*`, `__tsan_write*`, `__tsan_vptr_update`, `__tsan_vptr_read`, and function entry/exit calls through helper wrappers.

## Control flow
Tests perform controlled accesses from the main thread and helper threads. Expected-race tests arm the report expectation, perform unsynchronized conflicting operations, and verify that the report callback sees the expected type. Offset tests validate overlapping and non-overlapping shadow-cell behavior. Dead-thread tests ensure reports still name finished threads.

## Dependencies
It depends on `tsan_interface.h`, `tsan_test_util.h`, gtest, and C integer/size types.

## Integration points
These tests exercise `tsan_shadow.h`, race detection, report construction in `tsan_rtl_report.cpp`, thread lifecycle metadata, and mutex happens-before logic.

## Risks
The tests rely on deterministic report interception through the test `OnReport` hook. Shadow-cell offset assumptions are sensitive to access size and alignment. Vptr tests depend on special access-type classification.

## Test/build signals
Passing `TsanRtlTest` memory-operation cases indicates basic race/no-race classification and report callback behavior are intact.
