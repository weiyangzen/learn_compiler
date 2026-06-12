# Research: sources/linux/tools/testing/vsock/msg_zerocopy_common.h

## Purpose
This header declares the shared vsock zerocopy completion helper and provides fallback definitions for vsock-specific ancillary constants when the build headers lack them.

## Important APIs/Data Structures
It defines `SOL_VSOCK` as `287` and `VSOCK_RECVERR` as `1` if unavailable, and declares `vsock_recv_completion()`.

## Control Flow
There is no runtime control flow. Include-time logic supplies missing constants before users compile against newer zerocopy code on older header sets.

## Dependencies
The header depends on `<stdbool.h>` and the implementation in `msg_zerocopy_common.c`. Callers also need socket/error-queue support from the running kernel.

## Integration Points
Included by `vsock_perf.c`, `vsock_test_zerocopy.c`, and `vsock_uring_test.c` to keep completion validation identical across send paths.

## Risks
Hard-coded fallback constant values must remain aligned with kernel UAPI. If future kernels change completion cmsg semantics, this declaration remains valid but the implementation may need adjustment.

## Test/Build Signals
Build success on systems with and without current UAPI headers is the main signal. Runtime zerocopy test success confirms constants match the kernel.
