# Research: sources/linux/fs/proc/nommu.c

## Purpose
Provides a no-MMU `/proc/maps` view of global `vm_region` objects known to the kernel.

## Important APIs/data structures
`nommu_region_show()` formats one `struct vm_region`. `proc_nommu_region_list_seqop` iterates the global `nommu_region_tree` under `nommu_region_sem`. `proc_nommu_init()` registers the root `maps` proc entry on no-MMU builds.

## Control flow
Seq iteration takes `nommu_region_sem` for reading, advances through the rb-tree to the requested position, prints region address range, permissions, sharing mode, offset, device/inode, and optional file path, then releases the semaphore in `stop`.

## Dependencies
Depends on no-MMU VM region data, rb-tree traversal, VFS file/inode metadata, seq_file, procfs, and memory-management headers.

## Integration points
This file supplies the global `/proc/maps` implementation for no-MMU kernels, while `task_nommu.c` supplies per-task maps-style output.

## Risks
The global region tree must remain stable while iterating; holding `nommu_region_sem` across seq traversal is required. Path output depends on live file references in regions. The format mimics MMU maps output but has no page-table-backed semantics.

## Test/build signals
Build requires `!CONFIG_MMU`. Runtime signals include readable `/proc/maps`, correct ordering from `nommu_region_tree`, stable output during region changes, and no deadlocks around `nommu_region_sem`.
