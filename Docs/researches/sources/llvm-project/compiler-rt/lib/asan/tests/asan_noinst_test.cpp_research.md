# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_noinst_test.cpp

## Purpose
This file tests ASan runtime internals without compiling the test body with ASan instrumentation. It focuses on allocator behavior, quarantine, shadow poisoning queries, and low-level load/store callback entry points.

## Important APIs/Data Structures
It includes `asan_allocator.h`, `asan_internal.h`, `asan_mapping.h`, allocator interface headers, pthread wrappers, and `asan_test_utils.h`. Important helpers include `AsanInitCaller`, `MallocStress`, `PrintShadow`, `ThreadedQuarantineTestWorker`, `ThreadedOneSizeMallocStress`, `TestIsPoisonedNearMemEnd`, and `TestLoadStoreCallbacks`.

## Control Flow
A static initializer calls `__asan_init` before tests run. Tests allocate, free, stress multiple threads, inspect poisoned shadow regions, verify memory-boundary handling, and call ASan memory access callbacks directly. x86_64-specific macros generate register-preservation callback tests.

## Dependencies
It depends on direct ASan runtime object linkage provided by the no-instrumentation CMake path. It uses sanitizer internals, pthreads, allocator symbols, and architecture-specific callback functions.

## Integration Points
The CMake file places it in `ASAN_NOINST_TEST_SOURCES` with `asan_fake_stack_test.cpp` and `asan_test_main.cpp`. These tests validate runtime internals independent of compiler-inserted checks.

## Risks
Internal allocator and shadow mapping details can change. Threaded stress tests are timing-sensitive. x86_64 register callback tests are architecture-specific and must be guarded correctly.

## Test/Build Signals
Passing no-instrumentation tests confirm runtime allocator and shadow APIs work when called directly. Link failures usually indicate missing runtime object components or callback symbols.
