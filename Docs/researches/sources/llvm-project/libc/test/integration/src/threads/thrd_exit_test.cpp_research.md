# Research: sources/llvm-project/libc/test/integration/src/threads/thrd_exit_test.cpp

## Purpose
Integration test for `thrd_exit`, including thread-local C++ destructor execution in a libc integration binary that does not link the normal C++ runtime support.

## Important APIs/data structures
Uses `thrd_create`, `thrd_exit`, `thrd_join`, `thread_local A thread_local_a`, and a local `__cxa_thread_atexit` shim forwarding to `__cxa_thread_atexit_impl`.

## Control flow
The child mutates a `thread_local` object and calls `thrd_exit(0)`. The parent joins, asserts the destructor toggled `dtor_called`, then exits through `thrd_exit(0)` itself.

## Dependencies
Depends on libc thread entry points, integration assertions, `<threads.h>`, and the libc-provided thread-exit destructor backend.

## Integration points
Connects C11 thread termination to C++ thread-local cleanup, with a test-local ABI shim replacing libcxxabi linkage.

## Risks
Destructor ordering or missing `__cxa_thread_atexit_impl` linkage can produce false failures unrelated to basic thread creation.

## Test/build signals
The key signal is `dtor_called == true` after `thrd_join`; unreachable code after `thrd_exit` should not control success.
