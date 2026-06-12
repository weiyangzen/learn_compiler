# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_mac_test.cpp

## Purpose
This Apple-only GTest file validates ASan behavior around CoreFoundation allocators, Grand Central Dispatch worker threads, Objective-C/Foundation objects, malloc introspection, thread-specific data, and Darwin library entry points.

## Important APIs/Data Structures
It declares tests under `AddressSanitizerMac` and calls helpers from `asan_mac_test.h`, such as `CFAllocatorDefaultDoubleFree`, `TestGCDDispatchAsync`, `TestGCDSourceEvent`, `TestOOBNSObjects`, and `TestNSURLDeallocation`. It also uses CoreFoundation allocation APIs, pthreads, `malloc_zone_t`, and `mstats`.

## Control Flow
Most tests wrap helper functions in ASan death tests expecting double-free, heap-buffer-overflow, or related diagnostics. Some create pthreads to ensure allocator state crosses thread boundaries. GCD tests dispatch asynchronous blocks and wait for worker-triggered ASan reports.

## Dependencies
It depends on Apple frameworks and headers: Foundation, CoreFoundation, libdispatch, malloc zones, pthreads, and availability macros. CMake adds it only under `APPLE`.

## Integration Points
It is appended to `ASAN_INST_TEST_SOURCES` on Apple and pairs with `asan_mac_test_helpers.mm`, which contains Objective-C and block-based helper implementations.

## Risks
Platform APIs and allocator zone behavior vary across macOS versions. Disabled tests show known brittle areas. Death-test expectations are tied to ASan report wording and Darwin runtime interception details.

## Test/Build Signals
Passing `AddressSanitizerMac.*` tests in Apple ASan unit tests, plus successful Objective-C++ helper compilation and Foundation linking, are the key signals.
