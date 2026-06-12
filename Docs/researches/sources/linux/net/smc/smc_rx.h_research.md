# Research: sources/linux/net/smc/smc_rx.h

## Purpose

`smc_rx.h` declares the receive-side SMC socket APIs shared with the rest of the SMC protocol implementation.

## Important APIs and Data Structures

- `smc_rx_init()` initializes receive callbacks and receive-side connection state after connection establishment.
- `smc_rx_recvmsg()` receives from an SMC socket into a userspace message iterator or a pipe.
- `smc_rx_wait()` provides a generic wait helper with a caller-supplied readiness predicate.
- `smc_rx_data_available()` computes visible receive bytes by subtracting already peeked bytes from `conn->bytes_to_rcv`.

## Control Flow

The only inline control flow is `smc_rx_data_available()`, which reads the atomic receive byte counter and subtracts the caller's peek baseline. The declared functions are implemented in `smc_rx.c` and are invoked by socket operations, CDC receive paths, and TX cursor update paths.

## Dependencies

The header depends on Linux socket types and `smc.h` for `struct smc_sock` and `struct smc_connection`. It intentionally does not include the heavier CDC or core headers directly.

## Integration Points

SMC socket receive operations include this header to call `smc_rx_recvmsg()`. TX code includes it indirectly for receive availability checks, and connection setup calls `smc_rx_init()` to install the wakeup callback.

## Risks

`smc_rx_data_available()` returns an `int` derived from an atomic byte counter and a `size_t` peek value. Callers must ensure `peeked` does not exceed available bytes in normal paths and must interpret nonpositive values as no readable data. The wait helper's predicate contract is also important because it decides whether blocking receive loops wake or keep sleeping.

## Test and Build Signals

Build validation is straightforward under `CONFIG_SMC`. Runtime signals are covered by receive tests that exercise peek accounting, wait wakeups, splice-delayed receive space, and shutdown/error handling.
