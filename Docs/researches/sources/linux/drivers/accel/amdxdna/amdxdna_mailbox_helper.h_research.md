# Research: sources/linux/drivers/accel/amdxdna/amdxdna_mailbox_helper.h

## Purpose
- Declares the synchronous mailbox-wait helper contract used by AMD XDNA firmware message call sites.

## Important APIs/Data Structures
- Timeouts: `TX_TIMEOUT`, `RX_TIMEOUT`.
- Completion payload holder: `struct xdna_notify`.
- Convenience macro: `DECLARE_XDNA_MSG_COMMON(...)`.
- Exported helpers: `xdna_msg_cb()` and `xdna_send_msg_wait()`.

## Control Flow
- The header sets up the fixed send or receive timeout policy and the data shape used by callers to hand buffers, error state, and completions into mailbox callbacks.

## Dependencies
- Included by AIE2 message code and implemented by `amdxdna_mailbox_helper.c`.

## Integration Points
- Sits directly on top of the generic mailbox transport and underneath message-specific command marshalling.

## Risks
- Timeout constants are global policy knobs; changing them affects every synchronous mailbox transaction.
- The helper macro encourages a shared message layout, so any protocol variant that deviates from that pattern needs careful handling.

## Test/Build Signals
- Build signals: the macro and helper declarations compile anywhere mailbox request paths include them.
- Runtime signals: waiters complete cleanly on both normal responses and teardown paths.
