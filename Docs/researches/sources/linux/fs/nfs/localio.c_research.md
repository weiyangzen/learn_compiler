# Research: sources/linux/fs/nfs/localio.c

## Purpose
`localio.c` implements the NFS client local I/O bypass path for cases where the NFS server is local to the same host. It probes local server identity with an auxiliary RPC program, opens local `nfsd_file` handles, performs reads/writes through VFS iter operations, and commits through local `vfs_fsync_range()`.

## Important APIs/Data Structures
- `struct nfs_local_kiocb` wraps a `kiocb`, bio vectors, an NFS page I/O header, work item, local `nfsd_file`, and up to three iter segments for mixed buffered/direct local I/O.
- `struct nfs_local_fsync_ctx` carries local commit state through a workqueue.
- `nfs_server_is_local()` checks whether a client has local UUID state and the `localio_enabled` module parameter is true.
- `nfs_local_probe_async()` queues localio probing on `nfsiod_workqueue`.
- `nfs_local_open_fh()` opens a local filehandle for read or write mode.
- `nfs_local_doio()` starts local read/write page I/O.
- `nfs_local_commit()` performs local commit/fsync.

## Control Flow
The probe path binds `nfslocalio_program` to the existing RPC client, sends `LOCALIOPROC_UUID_IS_LOCAL`, and enables client localio only if UUID state and domain/net pointers were initialized. The open path rejects disabled or unsupported modes, then calls into the NFS-to-NFSD local filehandle API. The data path allocates `nfs_local_kiocb`, builds bio vectors from the page array, optionally splits direct I/O into misaligned start, aligned middle, and misaligned end segments, and queues read/write work on `nfslocaliod_workqueue`. Completion updates the NFS page I/O header and calls the same RPC completion callbacks that normal RPC would use. Commit queues fsync work and optionally waits synchronously for `FLUSH_SYNC`.

## Dependencies
The file depends on VFS file operations, SunRPC, NFS/NFSD localio APIs, workqueues, credentials, address helpers, pNFS declarations, and tracepoints. It uses `internal.h` for NFS page I/O and client lifecycle declarations.

## Integration Points
`internal.h` exports localio entry points and disabled stubs. `nfs3proc.c` optionally probes localio after successful NFSv3 reads/writes. Generic page I/O and commit code can pass a local `nfsd_file` into `nfs_initiate_pgio()` or `nfs_initiate_commit()` and receive completion through normal `rpc_call_ops`.

## Risks
This file is concurrency- and lifetime-sensitive. Local `nfsd_file` references must be released on every path. Mixed direct/buffered segment handling must correctly account partial completions and queued AIO. The code explicitly clears `hdr->res.replen` after local reads to avoid NFSv3 corruption when falling back to normal RPC. Misreported alignment from the backing filesystem, credential mismatches, or localio enable/disable races can force fallback or produce hard-to-debug data path failures.

## Test/Build Signals
Build signals require `CONFIG_NFS_LOCALIO` and the NFSD localio interfaces. Runtime signals include successful UUID probing, fallback when `localio_enabled=0`, local read/write/commit completion callbacks, direct I/O alignment traces, short I/O handling, server restart recovery, and clean fallback to network RPC without stale `replen` data.
