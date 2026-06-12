# Research: sources/llvm-project/libcxx/test/libcxx/thread/thread.threads/thread.thread.class/thread.thread.member/native_handle.pass.cpp

## Purpose
Validates libc++'s pthread-backed `std::thread::native_handle()` member on supported thread configurations. The test creates a real `std::thread`, retrieves its native `pthread_t`, checks the handle is nonzero, and joins the thread.

## Important APIs/Data Structures
`std::thread`, `std::thread::native_handle`, `pthread_t`, and a local callable `G` that tracks lifetime and operator execution with static counters.

## Control Flow
`main` constructs `G`, copies it into `std::thread`, reads `native_handle()`, asserts a nonzero pthread handle, then joins. `G::operator()` asserts that the copied callable is alive while the thread runs.

## Dependencies
Includes `<thread>`, `<new>`, `<cstdlib>`, `<cassert>`, and `test_macros.h`. It depends on pthread thread API exposure through libc++ and platform pthread types.

## Integration Points
Covers the libc++ extension point where `std::thread` exposes the platform handle type. It complements type-level native handle checks in the neighboring `types.pass.cpp` test.

## Risks
The test assumes pthread native handles compare meaningfully against `0`; this is why it is XFAILed on Windows and unsupported for external thread APIs. Missing join would terminate, so thread lifetime is central.

## Test/Build Signals
Lit gating excludes `no-threads` and `libcpp-has-thread-api-external`; Windows is expected to fail. A passing run means a pthread-backed thread can expose a usable native handle at runtime.
