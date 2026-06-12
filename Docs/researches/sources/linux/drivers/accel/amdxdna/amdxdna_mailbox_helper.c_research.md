# Research: sources/linux/drivers/accel/amdxdna/amdxdna_mailbox_helper.c

## Purpose
- Provides small convenience helpers that turn the generic mailbox callback interface into a synchronous request or response pattern for AMD XDNA firmware commands.

## Important APIs/Data Structures
- Completion callback: `xdna_msg_cb()`.
- Synchronous send wrapper: `xdna_send_msg_wait()`.
- Works with `struct xdna_notify` and `struct xdna_mailbox_msg` from `amdxdna_mailbox_helper.h`.

## Control Flow
- `xdna_send_msg_wait()` sends a mailbox message with a `xdna_notify` handle, then waits up to `RX_TIMEOUT` for the callback to complete the embedded completion.
- `xdna_msg_cb()` copies response bytes from MMIO into the caller-provided buffer when present, validates size, records callback error state, and completes the waiter even on transport shutdown.

## Dependencies
- Depends on the transport implementation in `amdxdna_mailbox.c`, completion primitives, and debug logging helpers.

## Integration Points
- Higher-level AIE2 firmware commands use this layer to avoid open-coding callback setup and completion waiting.
- The helper is part of the boundary between mailbox transport and command-specific marshalling code.

## Risks
- The helper assumes an exact response size; firmware protocol drift becomes an immediate `-EINVAL`.
- Timeouts are fixed constants, so unusually slow firmware responses will look like transport failures even if the mailbox is still alive.

## Test/Build Signals
- Build signals: linkage against mailbox send and completion primitives.
- Runtime signals: expected response payloads arrive before timeout and are copied into the provided buffers without size mismatches.
