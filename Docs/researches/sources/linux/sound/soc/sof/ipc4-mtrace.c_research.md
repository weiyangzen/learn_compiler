# Research: sources/linux/sound/soc/sof/ipc4-mtrace.c

## Purpose
`ipc4-mtrace.c` implements IPC4 firmware mtrace logging support. It configures firmware logging, maps per-core debug-window log slots, exposes trace data through debugfs, handles log-position notifications, and integrates with suspend/resume and firmware-crash handling.

## Important APIs/data structures
- Exports `ipc4_mtrace_ops`, a `struct sof_ipc_fw_tracing_ops` implementation.
- `struct sof_log_state_info` is the IPC payload for logging enable state, timers, and per-library priority masks.
- `struct sof_mtrace_core_data` tracks one DSP core's slot offset, host and DSP ring pointers, temporary read buffer, wait queue, and delayed-position state.
- `struct sof_mtrace_priv` stores global mtrace state and a flexible array of core data.
- Debugfs files include `mtrace/coreN`, `aging_timer_period`, `fifo_full_timer_period`, and `logs_priorities_mask`.

## Control flow
- `ipc4_mtrace_init()` checks firmware-reported trace size and platform mtrace type, allocates private state, initializes default logging masks and per-core wait queues, enables firmware logs, scans debug slots, and creates debugfs nodes.
- `ipc4_mtrace_enable()` first sends firmware system time, then sends the enable-logs state payload to basefw, moving the local state from disabled to initializing to enabled.
- `sof_mtrace_find_core_slots()` scans the debug descriptor page, finds debug-log slots, maps them to DSP core IDs, and handles any delayed position updates that arrived before slot discovery.
- `sof_ipc4_mtrace_update_pos()` is called by IPC notification paths to read the DSP write pointer from the mapped slot, align it down to 4 bytes, and wake readers.
- `sof_ipc4_mtrace_dfs_read()` waits for available data, copies circular log data out of the mailbox debug slot, writes the byte count followed by data to userspace, and updates the host read pointer in firmware-visible memory.
- `ipc4_mtrace_disable()` sends logging disable state, clears local pointers, and wakes blocked readers. Suspend/free call this path; resume re-enables logging; crash handling polls all cores once.

## Dependencies
- Depends on `ipc4-priv.h` for mtrace type and debug slot constants, SOF mailbox read/write helpers, debugfs, wait queues, scheduler/signal APIs, and IPC4 basefw parameter IDs.
- Requires `ipc4_data->mtrace_log_bytes` from firmware config query and `ipc4_data->mtrace_type == SOF_IPC4_MTRACE_INTEL_CAVS_2`.
- Depends on firmware debug window descriptor layout documented in the file header.

## Integration points
- Registered through `ipc4_mtrace_ops` in IPC4 private headers and selected by SOF firmware tracing infrastructure.
- Consumes log-buffer status notifications through `sof_ipc4_mtrace_update_pos()`.
- Exposes user-facing debugfs trace streams used by SOF trace tooling.
- Shares the debug window with telemetry and other debug-slot consumers.

## Risks
- Debug slot parsing assumes firmware descriptor layout and slot size; incorrect descriptor types or core IDs can leave logging unreadable.
- The debugfs read ABI prepends a u32 available count, so userspace readers must use the expected framing.
- Ring-buffer pointer arithmetic must stay bounded by slot size; corrupted DSP pointers can cause dropped or wrapped reads.
- Logging initialization failure deliberately disables tracing without failing audio bring-up, which can hide trace availability regressions unless logs are checked.
- In the inspected source there are duplicated lines in the read and disable paths, a build-quality signal to verify before compiling.

## Test/build signals
- Build with debugfs and IPC4 tracing support should catch struct, file-ops, and IPC payload mismatches.
- Runtime checks: `debugfs/.../mtrace/coreN` appears for each core, reads unblock after log notifications, priority masks can be read/written, and suspend/resume toggles logging cleanly.
- Fault tests should cover unavailable mtrace type, failed enable IPC, invalid core ID notifications, firmware crash polling, and readers blocked while tracing is disabled.
