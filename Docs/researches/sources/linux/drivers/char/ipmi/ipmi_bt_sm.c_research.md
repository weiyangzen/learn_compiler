# Research: sources/linux/drivers/char/ipmi/ipmi_bt_sm.c

## Purpose
Implements the BT system-interface state machine used by the host-side OpenIPMI `ipmi_si` driver. It handles request framing, BT status/control handshakes, retries, reset recovery, and response extraction independent of any specific bus backend.

## Important APIs/Data Structures
- `struct si_sm_data`: BT state, sequence number, I/O callbacks, request/response buffers, timeouts, retry counters, and BT capability-derived timing.
- State enum `bt_states`: `IDLE`, write phases, read phases, reset phases, restart, and `LONG_BUSY`.
- Core entry points exported through `bt_smi_handlers`:
  - `bt_init_data()`
  - `bt_start_transaction()`
  - `bt_get_result()`
  - `bt_event()`
  - `bt_detect()`
- Helpers `reset_flags()`, `drain_BMC2HOST()`, `read_all_bytes()`, `error_recovery()`.

## Control Flow
- `bt_detect()` first checks for bogus all-`0xFF` registers, then actively issues a `Get BT Capabilities` command to learn request/response timeout and retry counts.
- `bt_start_transaction()` frames the outgoing message with a length and sequence number and transitions to `BT_STATE_XACTION_START`.
- `bt_event()` is the heart of the state machine: it advances through host-to-BMC writes, waits for BMC consumption, waits for `B2H_ATN`, acknowledges it, reads the response bytes, validates `(NetFn, Seq, Cmd)` matching, and reports completion back to `ipmi_si`.
- Timeout and protocol errors route through `error_recovery()`, which retries, performs BT soft reset flows, or synthesizes IPMI error completions.

## Dependencies
- `ipmi_si_sm.h` transport-neutral state-machine interface.
- Low-level register I/O supplied by `struct si_sm_io`.
- IPMI message completion-code definitions.

## Integration Points
- Compiled into `ipmi_si.o`; not a standalone driver.
- Feeds the higher-level OpenIPMI message handler through the `si_sm_handlers` vtable.

## Risks
- Complex timing-sensitive state machine with many controller-specific quirks; regressions tend to appear as hangs or spurious retries.
- Debug output uses some static/shared helpers and assumes serialized state-machine use.
- Capability probing fallback silently keeps defaults when BT capabilities fail, which preserves functionality but can hide hardware-specific timing needs.

## Test/Build Signals
- Build signal is inclusion in `ipmi_si.o` when `CONFIG_IPMI_SI`.
- Runtime diagnostics include capability fetch warnings, retry/reset logs, and verbose state output when `bt_debug` is enabled.
