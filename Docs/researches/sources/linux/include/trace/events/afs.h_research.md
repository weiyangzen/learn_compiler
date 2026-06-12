# Research: sources/linux/include/trace/events/afs.h

## Purpose
This header defines the `afs` trace system for Andrew File System and YFS client behavior. It covers RPC creation, receive/send progress, callback handling, directory and vnode invalidation, file locking, server/volume/cell reference tracking, probing, operation rotation, and read receive completion.

## Important APIs/Data Structures
It declares many AFS/YFS operation enums such as `afs_fs_operation`, `afs_vl_operation`, `afs_cm_operation`, and `yfs_cm_operation`, plus trace reason enums for calls, servers, volumes, cells, files, protocol errors, locks, rotations, and address lists. Tracepoints snapshot `struct afs_call`, `struct afs_operation`, `struct afs_fid`, `struct afs_vnode`, `struct afs_server`, `struct afs_volume`, `struct afs_cell`, `struct afs_addr_list`, and `sockaddr_rxrpc` data.

## Control Flow
The header first defines operation and reason enums, exports their values with `TRACE_DEFINE_ENUM()`, then reuses the same macro tables as `__print_symbolic()` maps. Each `TRACE_EVENT` records stable identifiers such as debug ids, FIDs, operation ids, refs, abort/error codes, address indexes, callback breaks, and service ids. Print paths choose between AFS and YFS symbol tables for CM, VL, or FS calls where service ids differ.

## Dependencies
It includes `linux/tracepoint.h` and relies on AFS, RxRPC, file-locking, netfs, and address-list structures supplied by the including translation unit.

## Integration Points
AFS implementation code can trace request construction, RPC state changes, cache consistency decisions, endpoint probing, mount setup, and read-subrequest progress through the generated `afs:*` event namespace.

## Risks
Many events dereference nested structures in `TP_fast_assign`; call sites must pass live objects with stable fields. Symbolic tables are extensive and can drift if AFS/YFS operation values change. Address events copy remote socket state from RxRPC peers and assume valid indexes.

## Test/Build Signals
Good signals are successful enum single-definition behavior under repeated includes, valid `afs:*` format files, readable symbolic names for operations/reasons, and runtime traces during AFS mount, lookup, callback, lock, and read paths.
