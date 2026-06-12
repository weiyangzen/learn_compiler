# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/thread/native_handle/cancel.cc

## Purpose
Exercises `std::thread::native_handle` exposure and ABI assumptions around native handles. The source comments highlight: `In case the target system doesn't make sleep a cancellation point...`.

## Important APIs/data structures
Core standard types include `std::atomic<bool>`, `std::this_thread::sleep_for`, `std::chrono::milliseconds`, `std::thread`, `std::ref`. Key member operations exercised are `native_handle()`, `join()`.

## Control flow
`main` drives `f`. Threaded cases create worker threads or callbacks, synchronize through joins or shared state, and then assert the final observable behavior.

## Dependencies
Dependencies include POSIX thread support via `-pthread`, the configured gthreads backend, the standard threading runtime.

## Integration points
Integration points include clock and timeout behavior that depends on scheduler timing, real thread creation, joining, and OS scheduling, the implementation's native thread or mutex handle types.

## Risks
Primary risks are ABI and native-handle assumptions are implementation-specific and can break on new ports.

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-do run }; // { dg-options "-pthread" }; // { dg-require-effective-target c++11 }; // { dg-require-effective-target pthread }; // { dg-require-gthreads "" }.
