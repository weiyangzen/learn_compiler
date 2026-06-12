# Research: sources/linux/fs/proc/task_nommu.c

## Purpose
Provides no-MMU implementations of process memory summaries and `/proc/<pid>/maps`.

## Important APIs/data structures
`task_mem()`, `task_vsize()`, and `task_statm()` report memory usage for no-MMU tasks. `nommu_vma_show()` formats one VMA. `proc_pid_maps_ops` and `proc_pid_maps_operations` implement the per-process maps file. `maps_open()` stores `struct proc_maps_private` and pins the target mm through `proc_mem_open()`.

## Control flow
Memory summary helpers iterate VMAs under `mmap_read_lock()` and account VMA objects, backing `vm_region` storage, shared mappings, slack, task, files, fs, and sighand structures. The maps seq iterator pins the task and mm, takes a killable read lock, initializes a VMA iterator at the current file position, emits each VMA, and releases task/mm references on stop.

## Dependencies
Depends on no-MMU VMA/region structures, object sizing through `kobjsize()`, file/path metadata, ptrace-gated `proc_mem_open()`, mmap locks, seq_file, and proc internal map state.

## Integration points
PID proc definitions use `proc_pid_maps_operations` on no-MMU builds. Shared status/statm code calls the exported task memory helper names just as on MMU builds.

## Risks
The memory accounting is approximate and includes kernel object sizes, unlike MMU RSS/PSS accounting. It uses `current` for some shared object accounting inside `task_mem()`, so callers must understand the reporting context. Positioning uses VMA start addresses and `-1UL` as EOF sentinel.

## Test/build signals
Build requires `!CONFIG_MMU`. Runtime signals include readable `/proc/<pid>/maps`, stable output while mappings change, sensible `Mem`, `Slack`, and `Shared` lines in status-like consumers, and correct error returns when the task or mm exits.
