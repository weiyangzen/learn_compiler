# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/thread/native_handle/typesizes.cc

## Purpose
Exercises `std::thread::native_handle` exposure and ABI assumptions around native handles.

## Important APIs/data structures
Core standard types include `std::thread`.

## Control flow
`main` performs the check directly in a single linear scenario. Threaded cases create worker threads or callbacks, synchronize through joins or shared state, and then assert the final observable behavior.

## Dependencies
Dependencies include POSIX thread support via `-pthread`, the configured gthreads backend, the standard threading runtime.

## Integration points
Integration points include real thread creation, joining, and OS scheduling, the implementation's native thread or mutex handle types.

## Risks
Primary risks are ABI and native-handle assumptions are implementation-specific and can break on new ports.

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-do run }; // { dg-additional-options "-pthread" { target pthread } }; // { dg-require-effective-target c++11 }; // { dg-require-gthreads "" }.
