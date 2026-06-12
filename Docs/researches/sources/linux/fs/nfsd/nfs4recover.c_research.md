# Research: sources/linux/fs/nfsd/nfs4recover.c

## Purpose
`nfs4recover.c` implements stable client recovery tracking for NFSD NFSv4. It records clients that are allowed to reclaim state after server restart, loads those records during the grace period, removes obsolete records after grace, and chooses among nfsdcld pipefs tracking, older nfsdcld protocol, usermode-helper tracking, and legacy recovery-directory tracking.

## Important APIs and Data Structures
- `struct nfsd4_client_tracking_ops` abstracts the active recovery backend with `init`, `exit`, `create`, `remove`, `check`, `grace_done`, protocol version, and message length.
- Legacy recovery uses `user_recovery_dirname`, MD5-derived `HEXDIR_LEN` directory names, `nn->rec_file`, and reclaim records in `nn->reclaim_str_hashtbl`.
- Pipefs client tracking uses `struct cld_net` for the `nfsd/cld` rpc_pipefs pipe, upcall list, xid allocation, and optional legacy marker.
- `struct cld_upcall` wraps v1 or v2 `cld` messages plus a completion used to wait for userspace downcalls.
- Tracking implementations are represented by `nfsd4_cld_tracking_ops_v0`, `nfsd4_cld_tracking_ops`, `nfsd4_cld_tracking_ops_v2`, optional `nfsd4_umh_tracking_ops`, and optional `nfsd4_legacy_tracking_ops`.
- Public entry points are `nfsd4_client_tracking_init()`, `nfsd4_client_tracking_exit()`, `nfsd4_client_record_create()`, `nfsd4_client_record_remove()`, `nfsd4_client_record_check()`, `nfsd4_record_grace_done()`, `register_cld_notifier()`, and `unregister_cld_notifier()`.

## Control Flow
- Initialization starts in `nfsd4_client_tracking_init()`. If a backend has already been selected, it reuses it. Otherwise it tries modern nfsdcld pipefs tracking, may fall back to v0 nfsdcld, then optional usermode-helper and legacy recovery directory methods.
- Modern nfsdcld setup allocates reclaim hash state, creates an rpc_pipefs pipe, waits briefly for nfsdcld to open it, negotiates protocol version with `Cld_GetVersion`, starts grace with `Cld_GraceStart`, and loads reclaim records from userspace downcalls.
- Pipe upcalls allocate a unique xid, queue an RPC pipe message, sleep until `cld_pipe_downcall()` completes the matching upcall, and then inspect the returned status.
- During `Cld_GraceStart`, userspace can stream `-EINPROGRESS` downcalls. `__cld_pipe_inprogress_downcall()` imports client names and optional principal hashes into NFSD reclaim records.
- Record creation/removal for nfsdcld sends `Cld_Create` or `Cld_Remove`; v2 create hashes the client principal with SHA-256 so reclaim checks can validate the principal as well as the client name.
- Record checks look for a matching reclaim record loaded during grace, with optional legacy hash-name fallback and optional v2 principal-hash validation.
- Legacy recovery-directory mode opens `/var/lib/nfs/v4recovery`, loads hashed directory names into reclaim records, creates/removes client directories under root credentials, and purges unclaimed directories when grace ends.
- Usermode-helper mode invokes `/sbin/nfsdcltrack` with commands such as `init`, `create`, `remove`, `check`, and `gracedone`, passing selected context through environment variables.
- rpc_pipefs mount and unmount events are handled by a notifier that creates or unlinks the `nfsd/cld` pipe for each net namespace.

## Dependencies
- SUNRPC pipefs APIs: `rpc_mkpipe_data()`, `rpc_queue_upcall()`, `rpc_mkpipe_dentry()`, `rpc_unlink()`, and pipefs notifier registration.
- NFSD state and netns data for `nfs4_client_to_reclaim()`, `nfsd4_find_reclaim_client()`, `nfs4_release_reclaim()`, client flags, boot time, and recovery tracking state.
- Kernel crypto helpers for MD5 legacy recovery directory names and SHA-256 principal hashes.
- VFS helpers for legacy directory creation/removal/listing and root-credential override.
- Optional legacy tracking and usermode-helper code under `CONFIG_NFSD_LEGACY_CLIENT_TRACKING`.

## Integration Points
- NFSv4 state management calls `nfsd4_client_record_create()` when a client becomes stable, `nfsd4_client_record_remove()` when stable state is removed, and `nfsd4_client_record_check()` when deciding whether a reclaim is allowed.
- Grace-period completion calls `nfsd4_record_grace_done()` to tell the backend to end grace and purge or release old reclaim data.
- `nfs4_reset_recoverydir()` and `nfs4_recoverydir()` expose the legacy recovery directory path to control/configuration code.
- rpc_pipefs lifecycle notifications keep the nfsdcld pipe available when pipefs is mounted after NFSD initialization.

## Risks
- Recovery correctness depends on stable storage. Failing to create records can prevent valid reclaim; failing to remove records can allow stale clients to reclaim.
- Backend selection has subtle fallback rules: non-timeout nfsdcld failures try v0, then optional legacy methods; timeout skips v0 and falls back only if legacy support is present.
- Legacy recovery is restricted to `init_net`; container net namespaces reject it.
- Pipe upcalls wait for userspace and must handle pipe reopen races, `-EAGAIN`, `-EINPROGRESS`, destroyed messages, and mismatched message sizes.
- v2 principal-hash checking strengthens reclaim identity but can reject clients without a usable principal when a record includes a principal hash.
- The legacy directory code temporarily overrides credentials to root and mutates filesystem state; all paths must restore credentials and drop write access.

## Test and Build Signals
- Build coverage should include modern nfsdcld tracking; optional legacy/usermode paths require `CONFIG_NFSD_LEGACY_CLIENT_TRACKING`.
- Tests should cover successful nfsdcld v1/v2 initialization, nfsdcld absent timeout fallback, client create/remove/check calls, grace-start streamed reclaim records, grace-done cleanup, and rpc_pipefs mount/unmount notifier behavior.
- Legacy tests should cover recovery directory load, create, remove, purge-old, invalid directory names, and `nfs4_reset_recoverydir()`.
- Runtime signals include kernel info/warning messages selecting tracking backend, inability to initialize tracking, failed stable-storage create/remove, and failed grace completion.
