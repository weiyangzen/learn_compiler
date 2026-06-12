# Research: sources/linux/fs/smb/client/connect.c

## Purpose
`connect.c` is the SMB/CIFS client connection lifecycle core. It owns TCP/SMBDirect transport setup, the `cifsd` demultiplex thread, reconnect orchestration, SMB session and tree-connect reuse, mount-time connection assembly, multiuser tcon construction, superblock matching, and unmount teardown. When `CONFIG_CIFS_DFS_UPCALL` is enabled it also coordinates DFS-aware mount and reconnect failover through `dfs.c` and `dfs_cache.c`.

## Important APIs and Data Structures
- Transport APIs: `cifs_get_tcp_session()`, `cifs_find_tcp_session()`, `cifs_put_tcp_session()`, `ip_connect()`, `generic_ip_connect()`, and `ip_rfc1001_connect()` create, match, bind, connect, and release `struct TCP_Server_Info`.
- Reconnect APIs: `cifs_signal_cifsd_for_reconnect()`, `cifs_mark_tcp_ses_conns_for_reconnect()`, `cifs_reconnect()`, `cifs_reconnect_once()`, and the DFS-specific `reconnect_dfs_server()` mark server/session/tcon state and rebuild sockets.
- Session APIs: `cifs_get_smb_ses()`, `cifs_find_smb_ses()`, `__cifs_put_smb_ses()`, `cifs_negotiate_protocol()`, `cifs_setup_session()`, and `cifs_setup_ipc()` manage `struct cifs_ses`, authentication, channels, and IPC tcons.
- Tcon and mount APIs: `cifs_get_tcon()`, `cifs_put_tcon()`, `cifs_mount_get_session()`, `cifs_mount_get_tcon()`, `cifs_mount()`, `cifs_umount()`, `cifs_sb_tlink()`, and `cifs_construct_tcon()` manage `struct cifs_tcon`, `struct tcon_link`, and `struct cifs_mount_ctx`.
- Synchronization and state: global `cifs_tcp_ses_lock`, per-server `srv_lock`, per-session `ses_lock`/`chan_lock`, per-tcon `tc_lock`, `srv_mutex`, wait queues, delayed work items (`echo`, `reconnect`, `prune_tlinks`, `query_interfaces`), and refcounts (`srv_count`, `ses_count`, `tc_count`, `tl_count`).

## Control Flow
Mount setup starts in `cifs_mount()`. With DFS upcall support it calls `dfs_mount_share()`; otherwise it obtains a TCP session, SMB session, and tcon directly, rejects remote DFS paths as unsupported, optionally schedules multichannel setup, and attaches the resulting tcon to the superblock via `mount_setup_tlink()`.

`cifs_get_tcp_session()` first tries to reuse an existing `TCP_Server_Info` via `match_server()`. If none matches, it allocates a server object, copies context options and addresses, opens an RDMA or TCP socket, starts `cifs_demultiplex_thread()`, publishes the server on `cifs_tcp_ses_list`, and schedules echo work. The demultiplex thread continuously reads RFC1002 headers and SMB PDUs, finds matching MIDs through dialect operations, handles transform headers, callbacks, credits, oplock breaks, malformed responses, timeout-triggered reconnects, and exit cleanup.

`cifs_get_smb_ses()` reuses sessions when security, user, charset, DFS root session, and channel constraints match. Otherwise it allocates a new `cifs_ses`, copies credentials and domain details, negotiates protocol, runs session setup, records signing keys, attaches the session to the server, and opens an IPC tcon. `cifs_get_tcon()` similarly reuses a matching tree connection or allocates a new one, performs tree connect, validates encryption, leases, persistent/resilient handles, POSIX extensions, witness registration, directory leasing, and cache settings.

Reconnect flow moves in layers. Callers set `CifsNeedReconnect`, mark affected sessions and tcons, abort sockets and pending MIDs, then reconnect the socket. Successful reconnect transitions to `CifsNeedNegotiate`, queues server reconnect work, and wakes waiters. DFS reconnect resolves alternate referral targets from `dfs_cache_noreq_find()`, tries each target, and updates the cache target hint.

## Dependencies
This file depends on CIFS core types and helpers from `cifsglob.h`, `cifsproto.h`, `cifs_fs_sb.h`, `fs_context.h`, dialect operations from SMB1/SMB2 layers, socket APIs, keyring APIs, fscache, SMBDirect, server witness, and optional DFS helpers (`dfs.h`, `dfs_cache.h`, `dns_resolve.h`). It calls operation vectors such as `negotiate`, `sess_setup`, `tree_connect`, `tree_disconnect`, `open`, `check_message`, `find_mid`, `query_server_interfaces`, and `is_path_accessible`.

## Integration Points
`connect.c` is the mount and reconnect hub used by VFS superblock setup, path checks in `dir.c`, DFS referral walking in `dfs.c`, DFS cache refresh/failover in `dfs_cache.c`, DNS resolution in `dns_resolve.c`, fscache cookie setup, multichannel interface management, and witness notifications. `cifs_sb_tlink()` is used by file and directory operations to obtain the correct tcon for the current user on multiuser mounts.

## Risks
The highest risk areas are lock ordering across global/server/session/tcon locks, lifetime handoff between server/session/tcon refcounts, pending MID callback ownership during abort and demux exit, DFS reconnect target switching, and partial initialization failure paths. Superblock sharing is sensitive to mount option comparison, prepath handling, DFS origin paths, security type matching, and credential reuse. Socket reconnects can race with teardown, echo work, and channel updates. NetBIOS session fallback and `-EAGAIN` handling also affect mount reliability for port 139 and legacy servers.

## Test and Build Signals
Build coverage depends on configuration combinations: `CONFIG_CIFS_DFS_UPCALL`, `CONFIG_CIFS_SMB_DIRECT`, `CONFIG_KEYS`, `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`, `CONFIG_CIFS_SWN_UPCALL`, and debug options. Runtime signals include successful mount/unmount, superblock reuse, multichannel mounts, session reconnect after network loss, DFS failover to alternate targets, `mount.cifs` with `seal`, `persistent`, `resilient`, `witness`, `multiuser`, `nosharesock`, `nbsessinit`, and `ip=` options, plus tracepoints such as `trace_smb3_connect_done`, `trace_smb3_reconnect`, and tcon ref traces.
