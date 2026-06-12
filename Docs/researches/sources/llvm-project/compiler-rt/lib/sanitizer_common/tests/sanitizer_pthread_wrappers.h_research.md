# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_pthread_wrappers.h

## Purpose
This header provides portable thread helper wrappers for sanitizer unit tests, failing immediately on thread creation or join errors.

## Important APIs/Data Structures
On POSIX it defines `PTHREAD_CREATE` and `PTHREAD_JOIN` macros forwarding to `pthread_create` and `pthread_join` with `ASSERT_EQ`. On Windows it typedefs `pthread_t` to `HANDLE`, defines `PthreadHelperCreateThreadInfo`, and implements inline `PTHREAD_CREATE`, `PTHREAD_JOIN`, and `pthread_exit` using Win32 APIs.

## Control Flow
POSIX paths simply call pthread functions. Windows creation allocates a small start-data object, starts `CreateThread`, invokes the original `void *(*)(void *)` routine in a helper proc, deletes the start data, and joins through `WaitForSingleObject` and `CloseHandle`.

## Dependencies
It depends on `sanitizer_test_utils.h`; POSIX builds include `<pthread.h>`, while Windows relies on `windows.h` included through the test utilities.

## Integration Points
Many sanitizer_common tests use these wrappers to share threaded test logic across platforms without hand-checking error codes.

## Risks
The Windows shim intentionally does not support thread attributes or non-null return values, so tests needing those semantics cannot use it unchanged.

## Test/Build Signals
Successful compilation and use by threaded tests indicates the wrappers provide the expected minimal pthread-like interface for the sanitizer unit-test suite.
