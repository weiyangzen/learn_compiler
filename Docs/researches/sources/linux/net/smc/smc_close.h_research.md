# Research: sources/linux/net/smc/smc_close.h

## Purpose

`smc_close.h` is the public close-handling interface for the SMC socket layer. It declares timeout constants and the close/abort/release helpers implemented in `smc_close.c` and used by AF_SMC, CDC, and TX logic.

## Important APIs/data structures

- `SMC_MAX_STREAM_WAIT_TIMEOUT` bounds how long close and shutdown-write wait for prepared stream data to be sent when no socket linger setting overrides it.
- `SMC_CLOSE_SOCK_PUT_DELAY` is a close-related delay constant available to close users in this subsystem.
- `smc_close_wake_tx_prepared()` wakes close waiters that are blocked until prepared TX data drains.
- `smc_close_active()` performs full active close for release or `SHUT_RDWR`.
- `smc_close_shutdown_write()` performs write-side shutdown for `SHUT_WR`.
- `smc_close_init()` initializes per-connection close work.
- `smc_clcsock_release()` releases the internal TCP CLC socket attached to an SMC socket.
- `smc_close_abort()` sends a CDC abort flag for a connection.
- `smc_close_active_abort()` performs local abnormal termination and state cleanup.

## Control flow

The header itself has no executable control flow, but it defines the entry points used by the rest of the subset. AF_SMC initializes close work when a socket is initialized, calls active close on release or shutdown, and calls CLC socket release during final cleanup. CDC receive code queues close work when peer close state arrives and uses `smc_close_abort()` when validation or synchronization errors require abort signaling. TX drain code wakes close waiters through `smc_close_wake_tx_prepared()`.

## Dependencies

The header includes Linux workqueue definitions and `smc.h` for `struct smc_sock` and `struct smc_connection`. Implementations depend on socket state values, CDC close flags, TX helpers, and AF_SMC accept/CLC socket helpers.

## Integration points

- `af_smc.c` consumes active close, shutdown-write, initialization, active abort, and CLC release functions.
- `smc_cdc.c` consumes abort and close-work integration when peer CDC state flags arrive.
- TX code uses the close wake helper after prepared data is transmitted.
- `smc_close.c` provides the declared behavior and owns the state machine implementation.

## Risks

- The API expects callers to hold or manage socket references consistently. The header does not encode locking or reference preconditions, so misuse can cause races.
- Close functions have different semantics: `smc_close_abort()` only sends a CDC abort flag, while `smc_close_active_abort()` performs local teardown. Confusing them would leave state half-updated.
- Timeout constants affect user-visible close behavior and data-drain guarantees.
- `smc_clcsock_release()` is safe only when called in paths that coordinate with listen work and fallback callback restoration.

## Test/build signals

- Build signal is straightforward: all users should include this header without circular type issues.
- Behavioral tests should indirectly cover each exported helper through release, shutdown, CDC peer close/abort, TX-drain wakeups, and abnormal link-group termination.
- Lockdep and refcount instrumentation are especially useful for validating this API because the header-level contract is mostly implicit.
