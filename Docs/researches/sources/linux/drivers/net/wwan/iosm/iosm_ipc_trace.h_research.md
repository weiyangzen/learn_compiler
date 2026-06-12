# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_trace.h

## Purpose
Declares IOSM trace support and provides debugfs-conditional stubs. It defines trace state, trace context storage, and helper APIs for trace initialization, teardown, packet receive handling, and trace-channel identification.

## Important APIs/Data Structures
`enum trace_ctrl_mode` defines `TRACE_DISABLE` and `TRACE_ENABLE`. `struct iosm_trace` stores the relay channel, debugfs control file, IOSM IMEM pointer, device, opened IPC channel, channel ID, mutex, and mode. With `CONFIG_WWAN_DEBUGFS`, APIs are `ipc_trace_init`, `ipc_trace_deinit`, `ipc_trace_port_rx`, and inline `ipc_is_trace_channel`. Without debugfs, `ipc_is_trace_channel` always returns false and `ipc_trace_port_rx` frees the SKB.

## Control Flow
The header controls compile-time behavior: real trace support is available only when WWAN debugfs is enabled; otherwise receive paths can call the same functions without carrying debugfs dependencies. `ipc_is_trace_channel` checks whether trace state exists and whether a channel ID matches the configured trace channel.

## Dependencies
Depends on Linux debugfs and relay headers when enabled, and on IOSM channel configuration and IMEM operation headers. It uses `struct sk_buff`, `struct dentry`, `struct rchan`, `struct ipc_mem_channel`, and `enum ipc_channel_id`.

## Integration Points
Included by IOSM receive paths and trace implementation. It lets common code compile the same packet-dispatch logic regardless of debugfs configuration.

## Risks
The no-debugfs stub drops trace SKBs unconditionally, which is expected but must not be confused with a runtime trace-disable state. The inline channel check dereferences `ipc_mem->trace`; callers need a valid IMEM object. Changes to channel selection must stay aligned with `iosm_ipc_trace.c`.

## Test/Build Signals
Build matrix should include `CONFIG_WWAN_DEBUGFS=y` and disabled configurations. Enabled builds should verify debugfs files and relay reads; disabled builds should verify trace packets are freed without unresolved symbol references.
