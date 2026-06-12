# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_mac_test_helpers.mm

## Purpose
This Objective-C++ file implements Apple-specific helper routines used by ASan Mac tests. It covers CoreFoundation allocator misuse, Objective-C `+load` instrumentation, libdispatch worker-thread detection, dispatch source/group handling, Objective-C object out-of-bounds access, and NSURL deallocation.

## Important APIs/Data Structures
Important functions include `CFAllocatorDefaultDoubleFree`, `CFAllocatorSystemDefaultDoubleFree`, `worker_do_crash`, `wait_forever`, `TestGCDDispatchAsync`, `TestGCDReuseWqthreadsSync`, `TestGCDSourceEvent`, `TestGCDSourceCancel`, `TestGCDGroupAsync`, `TestOOBNSObjects`, and `TestNSURLDeallocation`. Objective-C classes `LoadSomething` and `FixedArray` provide startup and object-layout coverage.

## Control Flow
Allocator helpers allocate then double-free. GCD helpers schedule blocks that either allocate safely or perform one-byte-past-end accesses, then wait so ASan reports from worker threads. The `+load` method touches a startup string before normal initialization. Object tests create Foundation/Objective-C objects and trigger or exercise deallocation paths.

## Dependencies
It depends on CoreFoundation, Foundation, libdispatch blocks, pthread yielding, malloc/free, and Objective-C runtime semantics.

## Integration Points
The functions are declared in `asan_mac_test.h` and called from `asan_mac_test.cpp` death tests. CMake adds the file only for Apple instrumented tests.

## Risks
Asynchronous GCD tests can be timing-sensitive. Infinite waits are intentional but require the ASan crash to terminate the test. Apple framework behavior changes can alter diagnostics or object layouts.

## Test/Build Signals
Successful Objective-C++ compilation with Foundation/libdispatch and expected ASan deaths in Mac tests are the primary signals.
