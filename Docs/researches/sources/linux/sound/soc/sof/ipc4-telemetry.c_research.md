# Research: sources/linux/sound/soc/sof/ipc4-telemetry.c

## Purpose
`ipc4-telemetry.c` exposes the IPC4 firmware exception telemetry slot through a read-only debugfs file named `exception`. It lets userspace retrieve a firmware coredump/exception payload from the DSP debug window after skipping the slot separator word.

## Important APIs/data structures
- `sof_ipc4_query_exception_address()` finds the debug slot offset for `SOF_IPC4_DEBUG_SLOT_TELEMETRY` and returns an I/O memory pointer into the mailbox BAR.
- `sof_telemetry_entry_read()` implements the debugfs read operation with bounds checking, `memcpy_fromio()`, and `copy_to_user()`.
- `sof_telemetry_fops` provides `.open = simple_open` and `.read = sof_telemetry_entry_read`.
- `sof_ipc4_create_exception_debugfs_node()` allocates a `struct snd_sof_dfsentry`, registers it in `sdev->dfsentry_list`, and creates the debugfs file.

## Control flow
- Debugfs node creation is called once during IPC4 debug initialization.
- On read, the function rejects negative positions, clamps count to `SOF_IPC4_DEBUG_SLOT_SIZE - 4`, finds the telemetry slot, copies the whole slot payload into a temporary kernel buffer, copies the requested slice to userspace, updates `*ppos`, and frees the buffer.
- If the telemetry slot is not advertised, reads return `-EFAULT`.

## Dependencies
- Depends on debugfs, I/O memory helpers, SOF debugfs entry management, IPC4 debug slot constants from IPC4 headers, `sof_ipc4_find_debug_slot_offset_by_type()`, and `sdev->bar[sdev->mailbox_bar]`.
- Uses the coredump layout defined in `ipc4-telemetry.h` but does not parse it.

## Integration points
- Shares the IPC4 debug window descriptor model with mtrace and other debug-slot users.
- Debugfs consumers read `exception` as a binary blob matching `struct sof_ipc4_telemetry_slot_data` after the separator has been removed.
- The created `snd_sof_dfsentry` is integrated into SOF debugfs tracking through `sdev->dfsentry_list`.

## Risks
- A slot offset of zero is treated as not found; this matches the descriptor-page layout where data slots are after the first page, but would fail if the slot model changed.
- The code allocates and copies the full slot for every read, which is simple but can be wasteful for small reads.
- Telemetry reads are marked always accessible, so callers can read stale exception data unless higher-level lifecycle code clears or refreshes the slot.
- Incorrect mailbox BAR or debug-box setup causes I/O reads from the wrong address.

## Test/build signals
- Build with debugfs and IPC4 telemetry enabled should catch fops and DFS entry integration issues.
- Runtime checks: `exception` appears under SOF debugfs, read length is `SOF_IPC4_DEBUG_SLOT_SIZE - 4`, EOF behavior is correct, and missing telemetry slots return an error without crashing.
- Firmware exception tests should verify that the binary header bytes match the structures in `ipc4-telemetry.h`.
