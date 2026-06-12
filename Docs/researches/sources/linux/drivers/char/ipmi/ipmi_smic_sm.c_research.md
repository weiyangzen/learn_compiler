# Research: sources/linux/drivers/char/ipmi/ipmi_smic_sm.c

## Purpose
Implements the low-level SMIC protocol engine for SI-based IPMI, including request transmission, response collection, timeout handling, error recovery, and interface detection.

## Important APIs/data structures
- `struct si_sm_data`: SMIC-private state with current phase, I/O handle, read/write buffers, truncation flag, retry count, and timeout budget.
- `start_smic_transaction()`: validates request size, copies the outgoing payload, resets counters, and moves to `SMIC_START_OP`.
- `smic_event()`: the core finite-state machine over `SMIC_*` states.
- `smic_get_result()`: copies the assembled response, forcing a completion-code shape on too-short or truncated replies.
- `smic_smi_handlers`: exported implementation of `struct si_sm_handlers`.

## Control flow
- `init_smic_data()` initializes the private state and reports that the transport uses three I/O bytes.
- `smic_event()` reads flags/status, enforces timeout and busy handling, then advances through write-start/write-next/write-end, write-to-read transition, and read-start/read-next/read-end.
- Protocol violations or timeout expiration call `start_error_recovery()`, which retries up to `SMIC_MAX_ERROR_RETRIES` before declaring `SMIC_HOSED`.
- On success, `smic_event()` returns `SI_SM_TRANSACTION_COMPLETE`; `smic_get_result()` then exposes the response buffer.

## Dependencies
- Linux IPMI message definitions for completion/error codes.
- The generic SI state-machine interface from `ipmi_si_sm.h`.
- Register accessors supplied through `struct si_sm_io`.

## Integration points
- Plugged into the SI core through `smic_smi_handlers`.
- Consumes the generic byte access functions installed by the port/MMIO setup layers.

## Risks
- The driver is extremely sensitive to exact SMIC status/flag sequencing; any hardware quirk falls into recovery or `HOSED`.
- Buffers are capped at 80 bytes; overflow is converted into truncation/error semantics rather than dynamic growth.
- Debug logging can be noisy because `DEBUG` is forced on for `dev_dbg()`.

## Test/build signals
- Build signals are the exported `smic_smi_handlers` table and module parameter `smic_debug`.
- Runtime signals include explicit warnings when retries are exhausted, debug traces of state transitions, and `SI_SM_HOSED` returns on persistent protocol failure.
