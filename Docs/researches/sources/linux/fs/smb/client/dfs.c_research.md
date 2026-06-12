# Research: sources/linux/fs/smb/client/dfs.c

## Purpose
`dfs.c` implements DFS referral walking for SMB client mounts and DFS-aware tree reconnects. Its main job is to translate an original UNC or DFS link into a concrete target share, establish the needed TCP/session/tcon chain, handle nested DFS interlinks, preserve root sessions used for referrals, and keep tree connections aligned with refreshed DFS target hints.

## Important APIs and Data Structures
- Public APIs: `dfs_parse_target_referral()`, `dfs_mount_share()`, and the DFS-enabled `cifs_tree_connect()`.
- Mount helpers: `get_session()`, `set_root_smb_session()`, `setup_dfs_ref()`, `dfs_referral_walk()`, `__dfs_referral_walk()`, and `__dfs_mount_share()`.
- Target parsing: `parse_dfs_target()` combines `ref_walk_get_tgt()` with `dfs_parse_target_referral()`.
- Reconnect helpers: `target_share_matches_server()` and `tree_connect_dfs_target()` select and tree-connect referral targets.
- Core structures come from `dfs.h`: `struct dfs_ref_walk`, `struct dfs_ref`, `struct dfs_cache_tgt_list`, and `struct dfs_cache_tgt_iterator`.

## Control Flow
`dfs_mount_share()` begins by checking whether the requested UNC resolves through DFS. It sets up a `cifs_mount_ctx`, calls `__dfs_mount_share()`, and on success leaves the mount context with a valid server, session, and tcon for the concrete target.

`__dfs_mount_share()` stores the original full path, calls `dfs_referral_walk()`, validates that all connection layers exist, then records the DFS origin path on the resulting tcon and transfers root SMB session references from the referral walk into `tcon->dfs_ses_list`. It also schedules periodic DFS cache refresh work.

The referral walk starts with `setup_dfs_ref(NULL, rw)`, which builds a canonical referral path and calls `dfs_get_referral()` through the cache. `__dfs_referral_walk()` iterates targets in the current referral list. For each target it parses the target UNC into the mount fs context, drops previous mount connections, obtains a session, obtains a tcon, and checks whether the path is remote. If the target is another DFS link or interlink, `ref_walk_advance()` descends into the next nested referral level until a concrete target is found or `MAX_NESTED_LINKS` is exceeded.

`dfs_parse_target_referral()` builds a device name from the referral target `node_name` and any remaining prepath, parses it into the SMB3 fs context, then resolves the target host with `dns_resolve_unc()`. `update_fs_context_dstaddr()` is used when target parsing has to refresh destination address information.

For reconnects, the DFS-enabled `cifs_tree_connect()` differs from the non-DFS version in `connect.c`. It recognizes tcons whose server has a `leaf_fullpath`, queries cached target lists, tries tree connect against candidate targets, updates the target hint when one succeeds, and uses normal `TID_*` state transitions under `tc_lock`.

## Dependencies
`dfs.c` depends on `cifsproto.h` for mount/session/tcon helpers, `dns_resolve.h` for target host resolution, `fs_context.h` for SMB3 mount context parsing, `dfs.h` for referral-walk utilities, and `dfs_cache.h` indirectly through `dfs.h`. It relies on `cifs_mount_get_session()`, `cifs_mount_get_tcon()`, `cifs_mount_put_conns()`, `cifs_is_path_remote()`, `cifs_put_tcon()`, and `server->ops->tree_connect`.

## Integration Points
The file is invoked from the DFS-enabled branch of `cifs_mount()` in `connect.c`. It populates `ctx->dfs_root_ses`, `ctx->dfs_conn`, `ctx->prepath`, and `tcon->origin_fullpath`, which later affect superblock matching, serverino auto-disable, prefix-path behavior, DFS cache refresh, and reconnect failover. It also consumes target lists produced by `dfs_cache.c` and hostname resolution from `dns_resolve.c`.

## Risks
Nested referrals risk loops, stale target hints, and incorrect lifetime handling for root sessions; `MAX_NESTED_LINKS` and `ref_walk_free()` are the primary containment mechanisms. Path parsing must keep `path_consumed`, separators, target prepaths, and original full paths consistent. During target retries, the mount context is repeatedly mutated and existing connections are dropped, so error paths must leave no leaked session, tcon, target list, or fs-context string. DFS reconnect can connect to a different server/share, which invalidates assumptions about stable inode numbers and prefix paths.

## Test and Build Signals
Build coverage requires `CONFIG_CIFS_DFS_UPCALL`. Useful runtime signals are successful mount of DFS roots, DFS links, interlinks, nested links, failover across multiple targets, target hint updates, remount-triggered DFS refresh, and reconnect after target outage. Negative cases should include malformed referrals, DNS failures, exhausted nested links (`-ELOOP`), paths that remain remote, and tree-connect failures for some but not all targets.
