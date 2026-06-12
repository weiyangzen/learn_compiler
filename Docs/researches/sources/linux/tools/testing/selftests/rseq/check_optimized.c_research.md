# Research: sources/linux/tools/testing/selftests/rseq/check_optimized.c

## Purpose
This tiny test verifies that the optimized/no-libc rseq registration path can register the current thread.

## Important APIs/Data Structures
The only substantive API call is `__rseq_register_current_thread(true, false)`. The first argument requests the no-libc ownership path, and the second disables legacy allocation behavior.

## Control Flow
`main()` calls `__rseq_register_current_thread(true, false)` and returns `-1` on failure, `0` on success.

## Dependencies
The file depends on `rseq.h` and the local rseq library implementation in `rseq.c`. It also includes standard scheduler, signal, and time headers through the same pattern as other rseq tests, though they are not used directly.

## Integration Points
It is built as an extended rseq test binary by the Makefile and is likely used by the shell wrapper or build matrix to ensure optimized rseq sequences are available.

## Risks
The test has no skip logic; unsupported kernels or libc-owned rseq state can appear as hard failure depending on `__rseq_register_current_thread()` behavior.

## Test/Build Signals
A zero exit status is the sole success signal. Nonzero exit indicates that registration failed for the requested ownership mode.
