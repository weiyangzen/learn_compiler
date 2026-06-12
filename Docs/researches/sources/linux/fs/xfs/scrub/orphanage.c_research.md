# Research: sources/linux/fs/xfs/scrub/orphanage.c

## Purpose
This file implements online repair's orphanage support, modeled on `xfs_repair` placing disconnected files under `/lost+found`. It can create or find the orphanage, normalize its ownership, lock it with the scrub target, and move orphaned files into it.

## Important APIs/Data Structures
Major entry points include `xrep_orphanage_create`, `xrep_orphanage_iolock_two`, `xrep_orphanage_rele`, `xrep_orphanage_can_adopt`, `xrep_adoption_trans_alloc`, `xrep_adoption_compute_name`, `xrep_adoption_move`, and `xrep_adoption_trans_roll`. `struct xrep_adoption` from `orphanage.h` carries the scrub context, chosen name, parent pointer args, block reservations, and child link-count policy.

## Control Flow
Creation finds the root dentry, starts a no-permission create lookup for `lost+found`, creates it with mode `0750` if absent, validates that it is a directory, grabs its inode, and chowns it to root. Adoption first reserves resources and locks the orphanage plus child, computes a unique name based on the child's inode number, verifies the dcache, optionally adds an attr fork for parent pointers, creates the directory entry, updates timestamps/link counts/dotdot/parent pointers, emits a directory update hook, and invalidates stale dentries.

## Dependencies
The file depends on VFS dentry helpers, XFS directory creation/replacement, quota allocation and chown logic, parent-pointer APIs, attr-fork creation, transaction reservations, and scrub locking helpers.

## Integration Points
`nlinks_repair.c` and `parent_repair.c` use adoption to reconnect files that have no usable parent. Directory update hooks notify live scrub datasets after a move. Parent-pointer filesystems integrate through `xfs_parent_addname`.

## Risks
Important risks include readonly or shutdown filesystems, a non-directory `lost+found`, quota or space reservation failure, dcache/ondisk disagreement, and lock ordering around the orphanage and target inode. The code tolerates inability to create the orphanage in some setup paths, but actual adoption needs the inode and locks.

## Test/Build Signals
Tracepoints cover adoption checks, invalidation, and reparenting. Runtime success is visible through `/lost+found` creation, root ownership normalization, committed directory updates, and correct parent-pointer/dotdot updates for adopted directories.
