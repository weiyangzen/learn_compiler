# Research: sources/llvm-project/compiler-rt/lib/rtsan/tests/rtsan_test_functional.cpp

## Purpose
Provides end-to-end RTSan functional tests for representative C++ operations that should fail in realtime contexts and survive outside realtime contexts.

## Important APIs/Data Structures
Uses `RealtimeInvoke`, `ExpectRealtimeDeath`, and `ExpectNonRealtimeSurvival` from test utilities; RTSan public APIs; gtest; C++ containers, streams, mutexes, shared mutexes, threads, atomics, and exceptions. It defines platform macro `RTSAN_TEST_SHARED_MUTEX` and helper functions for std::function/lambda allocation tests.

## Control Flow
Each test builds a callable around an unsafe operation, asserts that running it inside `__rtsan_realtime_enter/exit` exits with RTSan failure, then runs it normally and expects survival. The disable/enable test enters realtime but manually bypasses checks around mutex locking.

## Dependencies
Depends on RTSan instrumentation (`-fsanitize=realtime` in CMake), interceptor coverage for allocation, sleep/yield, file streams, pthread/libc++ synchronization, thread creation, I/O, and exception-related allocation/locking.

## Integration Points
These are instrumented test sources in `tests/CMakeLists.txt`, so they validate both compiler-inserted realtime region support and runtime/interceptor behavior.

## Risks
C++ library implementation details determine which unsafe calls occur, so tests can be platform-sensitive. The large atomic test assumes small atomics are lock-free and large array atomics are not. Some operations may be optimized away without the provided compiler-memory hiding helper.

## Test/Build Signals
Passing `Rtsan-<arch>-Test` confirms representative realtime death behavior, non-realtime forwarding, shared mutex support where available, and `__rtsan_disable/__rtsan_enable` bypass behavior.

