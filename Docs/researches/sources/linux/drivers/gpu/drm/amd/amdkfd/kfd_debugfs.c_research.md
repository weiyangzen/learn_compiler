# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_debugfs.c

## Purpose

`kfd_debugfs.c` creates KFD debugfs entries for inspecting queue/device scheduler state, triggering a hardware-scheduler hang test, exposing memory-limit information, and publishing per-process PASID files. It is a diagnostic interface, separate from the `/dev/kfd` userspace ABI.

## Important APIs/Data Structures

- `kfd_debugfs_init()` creates `/sys/kernel/debug/kfd`, `/sys/kernel/debug/kfd/proc`, and top-level files `mqds`, `hqds`, `rls`, `hang_hws`, and `mem_limit`.
- `kfd_debugfs_fini()` removes the debugfs tree.
- `struct debugfs_proc_entry` tracks per-process debugfs directories in the local `procs` list.
- `kfd_debugfs_add_process()` creates `proc/<pid>/pasid_<gpu_id>` entries for each process-device data object.
- `kfd_debugfs_remove_process()` removes the matching process directory and list entry.
- `kfd_debugfs_open()` adapts a stored seq-file show callback from `inode->i_private` to `single_open`.
- `kfd_debugfs_hang_hws_write()` parses a GPU id from userspace and calls `kfd_debugfs_hang_hws(dev)`.
- `kfd_debugfs_pasid_read()` returns a PDD PASID through `simple_read_from_buffer`.

## Control Flow

Initialization creates the root and proc directories, initializes the local process list, and registers seq-file backed top-level debugfs files. The generic top-level read path stores each show function as debugfs private data and opens it through `single_open`.

The `hang_hws` write path bounds input to a 16-byte buffer, copies from userspace, parses a decimal GPU id, looks up the KFD node, and triggers the HWS hang helper if found. Its read side only prints usage text.

When a KFD process is added, the code allocates a `debugfs_proc_entry`, links it into `procs`, creates a directory named by the lead-thread PID, and creates one read-only PASID file per PDD. Removal locks `kfd_processes_mutex`, walks the list safely, removes the matching directory recursively, unlinks the entry, and frees it.

## Dependencies

The file depends on Linux debugfs, seq-file, uaccess, simple buffer read helpers, and KFD private process/device structures. It calls show/helper functions declared through `kfd_priv.h`, including MQD/HQD/RLS/memory-limit display helpers, `kfd_device_by_id`, and `kfd_debugfs_hang_hws`.

## Integration Points

- KFD module initialization and teardown call `kfd_debugfs_init()` and `kfd_debugfs_fini()`.
- Process creation/destruction paths call add/remove process helpers to keep per-process debugfs state synchronized.
- Top-level files expose internal scheduler and memory state from other KFD components through seq-file callbacks.
- The `hang_hws` write file provides an operator-triggered diagnostic hook into device-specific HWS hang behavior.

## Risks

- `debugfs_root` and `debugfs_proc` creation return values are not checked; later file creation relies on debugfs tolerating null/error dentries.
- The local `procs` list is modified without a lock in add but removed under `kfd_processes_mutex`; correctness depends on caller-side serialization for additions.
- `hang_hws` is write-only by mode but still defines a read callback through its fops; permission and debugfs behavior should be verified.
- PASID files store raw PDD pointers in `i_private`; process removal must remove debugfs entries before PDD memory can be freed.
- Input parsing for `hang_hws` only accepts a short decimal string and returns `-EINVAL` for malformed or unknown ids.

## Test/Build Signals

- Build coverage should include `CONFIG_DEBUG_FS` configurations used by the driver.
- Runtime checks should confirm root files appear under debugfs after KFD init and disappear after fini.
- Process tests should verify `proc/<pid>/pasid_<gpu_id>` creation/removal for processes with one or more PDDs.
- Read tests should exercise PASID output and top-level seq-file callbacks.
- Write tests should cover valid GPU ids, unknown GPU ids, oversized input, and malformed input for `hang_hws`.
