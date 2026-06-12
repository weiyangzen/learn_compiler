# Research: sources/linux/fs/nfsd/export.c

## Purpose
`export.c` implements NFSD export discovery, validation, cache population, display, and teardown. It owns the two export-facing SunRPC caches: one mapping client and exported path to `svc_export`, and another mapping client and filehandle fsid fragments to `svc_expkey`.

## Important APIs/Data Structures
- `nfsd_export_wq_init()` and `nfsd_export_wq_shutdown()` allocate and destroy the workqueue used for deferred RCU releases.
- `nfsd_export_init()`, `nfsd_export_flush()`, and `nfsd_export_shutdown()` create, purge, unregister, drain, and destroy per-network-namespace export caches.
- `rqst_exp_get_by_name()`, `rqst_exp_find()`, `rqst_exp_parent()`, and `rqst_find_fsidzero_export()` are request-context lookup helpers.
- `exp_pseudoroot()` composes the NFSv4 pseudoroot filehandle from the `fsid=0` export.
- `check_xprtsec_policy()`, `check_security_flavor()`, and `check_nfsd_access()` enforce transport security and RPC authentication flavor policy.
- Internal cache object types are `struct svc_export` and `struct svc_expkey`, with cache templates, match/init/update/show/parse callbacks, krefs, and `rcu_work`.

## Control Flow
Export cache input arrives via the SunRPC cache parser paths. `svc_export_parse()` parses client, path, expiry, flags, anon ids, fsid, optional `fsloc`, `uuid`, `secinfo`, and `xprtsec` tokens, validates the export with `check_export()`, initializes pNFS layout metadata, then updates the export cache. `expkey_parse()` parses client, fsid type, fsid, expiry, and optional path, then updates the expkey cache.

Request-time lookup starts from client authentication domains and either a path or fsid. `rqst_exp_get_by_name()` first checks the AUTH_SYS client, optionally falls back to the GSS client, and prefers exports that have explicit `secinfo`. `rqst_exp_find()` performs the same fallback via the expkey cache. Access checks first match TLS/mTLS policy, then validate RPC auth flavor or permitted GSS bypass cases.

Release flow is deferred: cache put callbacks queue `svc_export_release()` or `expkey_release()` to `nfsd_export_wq`, and namespace shutdown performs `rcu_barrier()` plus workqueue flush before destroying caches.

## Dependencies
- Linux VFS path and export support: `kern_path()`, `path_put()`, `exportfs_may_export()`, `struct path`, `struct inode`.
- SunRPC auth and cache infrastructure: `auth_domain`, `cache_detail`, `cache_create_net()`, `cache_register_net()`, `cache_purge()`, `sunrpc_cache_pipe_upcall()`.
- NFSD helpers from `nfsd.h`, `nfsfh.h`, `netns.h`, `pnfs.h`, `filecache.h`, and `trace.h`.
- Transport flags from `svc_xprt` for TLS and peer-auth policy.

## Integration Points
- `nfsd_net` stores `svc_export_cache` and `svc_expkey_cache` per namespace.
- Filehandle verification and composition code uses export lookups to bind NFS filehandles to paths.
- NFSv4 pseudofs, `SECINFO`, referrals/migration, pNFS layout setup, and transport-security export options all use fields populated here.
- `/proc` or cachefs seq output uses `nfs_exports_op` and the show callbacks to expose export state and stats.

## Risks
- Cache lifetime is RCU/workqueue based; missing `rcu_barrier()` or workqueue flush during teardown risks use-after-free.
- Export validation rejects idmapped mounts, invalid filesystem export ops, unsupported subtree checking, and non-device filesystems without explicit fsid/uuid.
- Security behavior depends on correct interaction between `secinfo`, legacy GSS clients, AUTH_SYS fallback, and `xprtsec` bitmasks.
- Parser paths accept extensible optional tokens and intentionally ignore unknown trailing fields, so user-space/kernel feature skew can hide unsupported settings.
- Export stat counters and pNFS layout fields are tied to export lifetime and must be destroyed or reset with the export object.

## Test/Build Signals
- Build coverage should include `CONFIG_NFSD`, `CONFIG_NFSD_V4`, pNFS, and TLS-enabled server configurations.
- Useful runtime signals are successful export cache registration, mountd cache upcalls, `exports` seq output, and tracepoints such as export and expkey update events.
- Behavioral tests should cover positive/negative export cache entries, `fsid=0` pseudoroot lookup, AUTH_SYS versus GSS fallback, `secinfo`, and TLS/mTLS `xprtsec` access denial.
