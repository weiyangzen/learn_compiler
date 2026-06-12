# Research: sources/gcc/libgo/misc/cgo/test/sigprocmask.c

## Purpose
This fixture verifies that a signal mask set on a C-created thread survives a round trip into Go and back.

## Important APIs/Data Structures
The main APIs are `CheckBlocked`, `RunSigThread`, the worker `sigthreadfunc`, and the external Go callback `IntoGoAndBack`. The test uses `sigset_t`, `pthread_create`, `pthread_join`, and `nanosleep`.

## Control Flow
The worker thread blocks `SIGIO` with `sigprocmask`, calls into Go, and returns. `CheckBlocked` inspects the current mask and reports whether `SIGIO` is blocked. `RunSigThread` retries thread creation on `EAGAIN` with an increasing backoff and joins the worker once creation succeeds.

## Dependencies
It depends on POSIX signals and threads and is excluded on Windows. The Go side must provide the callback that enters and exits Go runtime code without disturbing the mask.

## Integration Points
This file sits in the cgo signal-mask regression tests, checking that Go runtime thread setup does not accidentally reset a C thread’s blocked-signal state.

## Risks
Signal-mask behavior can vary subtly by platform and thread library. The retry loop handles transient thread-creation failures, but the test still depends on timing and proper callback setup.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
