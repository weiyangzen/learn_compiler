# Research: sources/linux/fs/afs/internal.h

## Purpose
`internal.h` is the private coordination header for the Linux AFS client implementation. It centralizes the internal type system, state flags, inline helpers, debug macros, and cross-file prototypes that bind cells, VL servers, file servers, volumes, vnodes, RxRPC calls, mount contexts, validation, security permits, and operation rotation into one subsystem.

## Important APIs/Data Structures
- `struct afs_fs_context` carries parsed mount parameters, selected cell, volume, key, dynamic-root mode, and file-locking behavior.
- `struct afs_net` is per-network-namespace state: RxRPC socket, cell trees, procfs lists, fileserver probe queues, sysname substitutions, address preferences, and statistics counters.
- `struct afs_cell`, `struct afs_vlserver`, `struct afs_vlserver_list`, `struct afs_server`, `struct afs_server_list`, and `struct afs_volume` model the AFS namespace hierarchy and its mutable server/volume topology.
- `struct afs_vnode` extends `netfs_inode` with AFS FID/status, callback state, validation locks, symlink/directory storage, writeback keys, file locks, and permit caches.
- `struct afs_call`, `struct afs_call_type`, `struct afs_operation`, and `struct afs_operation_ops` describe RxRPC calls and higher-level file-server operations with retry/rotation state.
- Inline helpers include `AFS_FS_I()`, `AFS_VNODE_TO_I()`, `afs_net()`, `afs_make_op_call()`, call-state transitions, cache invalidation, callback promise setters, and operation error accumulation.

## Control Flow
This header does not execute a top-level algorithm; it defines the contracts used by the source files. Mounts populate `afs_fs_context`, superblocks own `afs_super_info`, vnodes drive validation and file operations, file-server calls are represented by `afs_operation`, and RxRPC packets are marshalled through `afs_call`. Most source files include this header and then implement one slice of the declared subsystem.

## Dependencies
The header depends heavily on kernel VFS, netfs, RxRPC, keyrings, RCU, workqueues, timers, red-black trees, IDR, fscache, DNS resolver, and network namespace APIs. It also includes the public AFS protocol headers `afs.h` and `afs_vl.h`, and later includes AFS trace events.

## Integration Points
`main.c` initializes `afs_net`; `super.c` consumes mount and inode structures; `rxrpc.c` owns `afs_call`; `rotate.c` owns fileserver selection in `afs_operation`; `security.c` owns `afs_permits`; `server.c` and `server_list.c` manage server records; `vl_alias.c` and `vl_list.c` manage VL/cell discovery; `validation.c` uses vnode/volume callback counters; `proc.c` exposes many of these records.

## Risks
The file is a broad shared contract, so field or flag changes can silently break concurrency assumptions across many implementation files. RCU pointers, refcounts, atomic counters, and lock annotations must remain paired with their users. The operation and callback state machines are especially sensitive because stale server lists or callback promises can cause cache incoherency.

## Test/Build Signals
Build coverage comes from compiling the AFS filesystem with its optional configs, especially `CONFIG_AFS_FSCACHE`, `CONFIG_PROC_FS`, `CONFIG_RXGK`, `CONFIG_AFS_DEBUG`, and `CONFIG_AFS_DEBUG_CURSOR`. Runtime signals include tracepoints declared via `trace/events/afs.h`, assertion macros, procfs status, and subsystem teardown checks for outstanding calls, servers, and inodes.
