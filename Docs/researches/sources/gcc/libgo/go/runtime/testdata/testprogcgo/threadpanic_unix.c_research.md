# Research: sources/gcc/libgo/go/runtime/testdata/testprogcgo/threadpanic_unix.c

## Purpose
This Unix-specific helper starts a native pthread that immediately calls back into Go code intended to panic. The point is to test panic handling when the originating thread is created in C rather than by the Go runtime.

## Important APIs/Data Structures
- External Go function declaration: `gopanic(void)`
- Static thread entry: `die(void* x)`
- Public starter: `start(void)`
- Pthread API: `pthread_t`, `pthread_create`

No custom structs are used.

## Control Flow
`start` creates a pthread whose entry point is `die`. `die` calls `gopanic()` and returns `0`. If `pthread_create` fails, `start` prints a diagnostic message. The helper does not join the thread; it only launches it.

## Dependencies
- `<pthread.h>`, `<stdlib.h>`, `<stdio.h>`
- Build tags exclude Plan 9 and Windows
- Exported Go function `gopanic`

## Integration Points
- The Go runtime test can call `start` to create a non-Go thread and observe whether cgo/runtime panic handling works correctly on that thread.
- Because the thread originates in C, this file probes runtime attachment and panic path correctness for external threads.

## Risks
- No join or synchronization is provided, so the surrounding test must manage timing and process lifetime.
- Failure reporting is only via `printf`, which is adequate for tests but not structured.
- The behavior being tested is inherently cross-runtime and timing-sensitive.

## Test/Build Signals
- The platform split with a Windows companion file shows the test covers per-OS thread creation APIs.
- Calling a Go panic function from a foreign pthread is a strong signal this is runtime boundary validation, not ordinary application logic.
