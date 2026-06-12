# Research: sources/linux/tools/testing/selftests/net/lib/xdp_helper.c

## Purpose
`xdp_helper.c` is a small AF_XDP socket helper. It verifies AF_XDP support and binds an XDP socket to a requested interface index and queue, optionally forcing zero-copy mode, then waits under kselftest parent control.

## Important APIs/Data Structures
- `UMEM_SZ` and `NUM_DESC` define a simple UMEM region and ring sizes.
- `struct xdp_umem_reg` configures UMEM.
- `struct sockaddr_xdp` carries ifindex, queue id, and optional `XDP_ZEROCOPY`.
- `ksft_ready()` and `ksft_wait()` synchronize lifecycle with the harness.

## Control Flow
`main` validates arguments, creates an `AF_XDP` socket, supports a probe mode of `- -`, mmaps UMEM, registers UMEM and rings with `setsockopt`, binds to the requested interface/queue with limited retry on `EBUSY`, signals ready, waits for parent termination, and closes the socket.

## Dependencies
It depends on Linux `AF_XDP` UAPI, `mmap`, `setsockopt(SOL_XDP, ...)`, `bind`, interface indexes, queue IDs, and `ksft.h`.

## Integration Points
Built by `net/lib/Makefile` as `xdp_helper`. Python tests can run it via `bkg(..., ksft_wait=...)` to hold an XSK open and inspect kernel queue state.

## Risks
Many `setsockopt` calls do not check return values, so bind failure may be the first visible setup error. Zero-copy support is device-dependent. Returning `-1` for missing `AF_XDP` is a special convention callers must understand.

## Test/Build Signals
Probe mode prints AF_XDP support and exits zero when supported. Bind mode signals readiness through kselftest pipes and exits zero after the parent releases it.
