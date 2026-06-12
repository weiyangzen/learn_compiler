# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_trace.c

## Purpose
Provides IOSM modem trace capture through debugfs and relayfs. It opens a dedicated IOSM control channel for trace data on demand, writes incoming trace SKBs into a relay channel, and exposes a `trace_ctrl` file for enabling or disabling capture.

## Important APIs/Data Structures
Exports `ipc_trace_init`, `ipc_trace_deinit`, and `ipc_trace_port_rx`. Key data is `struct iosm_trace` from the header, the relay channel `ipc_rchan`, the debugfs control dentry, a trace control mutex, and trace mode enum values. Constants define 128 KiB sub-buffers, 32 sub-buffers, and debugfs file names `trace` and `trace_ctrl`.

## Control Flow
Initialization fetches channel configuration for `IPC_MEM_CTRL_CHL_ID_3`, initializes the IOSM control channel, allocates `iosm_trace`, creates `trace_ctrl`, and opens the relay channel. Writing `1` to `trace_ctrl` opens the system trace port with `ipc_imem_sys_port_open`; writing `0` closes it, flushes relay data, and marks tracing disabled. Incoming trace packets call `relay_write` when the relay channel exists, then free the SKB. Relay callbacks create/remove debugfs files and drop data when buffers are full.

## Dependencies
Depends on `CONFIG_WWAN_DEBUGFS`, Linux debugfs, relayfs, simple file operations, IOSM channel configuration, and IMEM system port open/close operations.

## Integration Points
Trace channel packets are identified through `ipc_is_trace_channel` in the header and routed to `ipc_trace_port_rx`. User space controls capture through debugfs and reads binary trace data from the relay file.

## Risks
Trace enable/disable is serialized by `trc_mutex`, but data reception only checks `ipc_rchan`; trace packets can be dropped if relay buffers fill. `ipc_trace_init` does not explicitly fail when debugfs or relay creation fails, leaving partially functional trace state. Control writes accept only numeric mode values and silently ignore redundant transitions.

## Test/Build Signals
Requires debugfs-enabled WWAN builds. Tests should cover enabling/disabling trace, relay file creation, full relay-buffer drops, port close with `relay_flush`, and packet routing through the trace channel. Runtime signals include ratelimited relay full errors and `-EIO` when the trace channel cannot open.
