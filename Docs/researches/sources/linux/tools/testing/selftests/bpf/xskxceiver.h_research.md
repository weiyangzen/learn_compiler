# Research: sources/linux/tools/testing/selftests/bpf/xskxceiver.h

## Purpose
This header defines public constants and fallback socket-family values for the AF_XDP `xskxceiver` selftest.

## Important APIs/data structures
- Fallback definitions for `SOL_XDP`, `AF_XDP`, and `PF_XDP`.
- Test constants such as `MAX_TEARDOWN_ITER`, `MAX_ETH_JUMBO_SIZE`, `SOCK_RECONF_CTR`, `RX_FULL_RXQSIZE`, `UMEM_HEADROOM_TEST_SIZE`, `XSK_UMEM__INVALID_FRAME_SIZE`, `RUN_ALL_TESTS`, and `NUM_MAC_ADDRESSES`.
- Header guard `XSKXCEIVER_H_`.

## Control flow
There is no control flow. The constants configure test iteration limits, frame-size edge cases, socket reconfiguration behavior, and interface/socket family compatibility.

## Dependencies
It depends on standard integer limits and Linux AF_XDP values. Fallback definitions allow older headers to compile tests against kernels that still provide the runtime socket family.

## Integration points
It is included by `xskxceiver.c` and related AF_XDP selftest support files. Constants define shared expectations for packet sizes, teardown retries, and test selection.

## Risks
- Fallback numeric socket constants must match kernel UAPI values.
- Size constants can become stale as AF_XDP jumbo or metadata limits evolve.
- Changing `RUN_ALL_TESTS` or frame-size constants changes command-line semantics and coverage.

## Test/build signals
Build signal is successful inclusion by `xskxceiver` sources. Runtime signal is that AF_XDP tests use the intended limits and can run on systems with older userspace headers.
