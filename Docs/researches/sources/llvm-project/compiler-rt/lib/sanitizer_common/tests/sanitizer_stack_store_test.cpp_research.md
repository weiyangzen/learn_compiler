# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_stack_store_test.cpp

## Purpose
This test validates `StackStore`, the sanitizer component that stores stack traces compactly and can pack them for memory savings.

## Important APIs/Data Structures
It uses `StackStore`, `StackTrace`, stack identifiers, atomic/hash helpers, and a `StackStoreTest` fixture. Tested APIs include storing traces, loading traces, measuring allocated bytes, checking `isReadyToPack`, and pack/unpack flows.

## Control Flow
Basic tests store empty and non-empty traces, retrieve them, and check allocation accounting. Parameterized pack tests create many stack traces, optionally pack storage, then verify traces are preserved or that failure paths are handled.

## Dependencies
The file depends on `sanitizer_stack_store.h`, sanitizer atomic/hash/stacktrace headers, GoogleTest, and STL algorithms/numeric/vector.

## Integration Points
Stack storage backs stack depot and reporting features where many repeated traces must be kept with bounded memory overhead.

## Risks
Pack tests can be sensitive to allocator limits, trace sizes, and compression thresholds. They also validate internal readiness heuristics rather than only public behavior.

## Test/Build Signals
Passing indicates stack trace storage, retrieval, memory accounting, and optional packing remain consistent.
