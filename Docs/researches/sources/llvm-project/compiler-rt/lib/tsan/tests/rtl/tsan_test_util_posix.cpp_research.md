# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/rtl/tsan_test_util_posix.cpp

## Purpose
This file implements POSIX-backed helper classes for TSan RTL tests, including report interception, user mutex wrappers, and controllable worker threads.

## Important APIs/data structures
It implements `ThreadSanitizer::TearDown`, test `__tsan::OnReport`, `TestMutexBeforeInit`, `UserMutex` methods, `ScopedThread::Impl`, event structures, and `ScopedThread` command methods such as `Access`, `Lock`, `Unlock`, `Memcpy`, and `Memset`.

## Control flow
The helper starts worker pthreads that wait on a mutex/condition event queue. Test methods enqueue events, the worker executes TSan interface operations or pthread-like mutex actions, then signals completion. The custom `OnReport` checks expected report type and records that the expected report occurred.

## Dependencies
It depends on sanitizer atomics, TSan public interfaces, runtime report types, POSIX pthreads, libc utilities, and gtest assertions from the header.

## Integration points
This is the execution engine behind most `TsanRtlTest` cases. It connects helper abstractions to real TSan interface calls and report callbacks.

## Risks
Event queue synchronization is central to test determinism. The report hook uses thread-local expectation state, so tests must arm expectations on the reporting thread as intended. Allocation and address alignment helpers influence shadow-offset tests.

## Test/build signals
Passing the RTL test suite validates this helper. Link failures for `ScopedThread` or `UserMutex` symbols indicate CMake/platform source selection problems.
