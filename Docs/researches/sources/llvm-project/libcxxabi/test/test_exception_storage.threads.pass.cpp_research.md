# Research: sources/llvm-project/libcxxabi/test/test_exception_storage.threads.pass.cpp

## Purpose
Checks that libc++abi exception-global storage is distinct per running thread.

## Important APIs/Data Structures
Uses `__cxa_get_globals`, `__cxa_get_globals_fast`, `std::thread`, a mutex/condition-variable barrier, and vectors of returned globals pointers.

## Control Flow
The test starts one worker per hardware thread (or four fallback workers), each records its globals pointer and waits at a barrier so all storages are live together. After joining, the pointers are sorted and checked for duplicates.

## Dependencies
Direct includes/imports: test_macros.h, algorithm, condition_variable, functional, mutex, thread, utility, vector. Lit annotations: UNSUPPORTED: c++03, no-threads. Part of the listed libcxxabi test slice and integrated through LLVM lit naming conventions such as `.pass.cpp`, `.compile.pass.cpp`, or `.pass.sh.s`.

## Integration Points
For libcxxabi, this file connects to the ABI test suite through lit discovery and to runtime/compiler ABI entry points through its includes and test scenario.

## Risks
TLS bugs may be hidden if threads do not overlap, which is why the manual barrier is significant. Duplicate globals would indicate cross-thread exception-state corruption.

## Test/Build Signals
Unsupported for C++03 and `no-threads`; success is non-null matching normal/fast pointers within each thread and no duplicates across threads.

