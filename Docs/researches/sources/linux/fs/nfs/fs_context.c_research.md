# Research: sources/linux/fs/nfs/fs_context.c

## Purpose
`fs_context.c` implements NFS mount context creation, option parsing, legacy binary mount-data conversion, validation, duplication, cleanup, and filesystem type registration for `nfs` and `nfs4`. It translates user-provided mount parameters into `struct nfs_fs_context` and dispatches to the selected NFS protocol module to create or reconfigure a superblock.

## Important APIs/data structures
The parameter table `nfs_fs_parameters[]` maps textual mount options to `enum nfs_param` values. Constant tables parse values for NFS versions, transport protocols, security flavors, transport security policy, lookup cache mode, local lock mode, write policy, fatal network errors, and readdirplus policy.

Important functions include:

- `nfs_fs_context_parse_param()` for one option at a time.
- `nfs_parse_security_flavors()`, `nfs_parse_xprtsec_policy()`, and `nfs_parse_version_string()` for structured option values.
- `nfs_validate_transport_protocol()` and `nfs_set_mount_transport_protocol()` for transport normalization.
- `nfs_parse_source()` for splitting `host:path` source strings, including bracketed IPv6 hostnames.
- `nfs23_parse_monolithic()` and `nfs4_parse_monolithic()` for legacy binary mount APIs.
- `nfs_fs_context_validate()` for final consistency checks and protocol module selection.
- `nfs_get_tree()` for invoking the protocol module's tree construction path.
- `nfs_fs_context_dup()` and `nfs_fs_context_free()` for fs_context lifetime.
- `nfs_init_fs_context()` for defaults and reconfigure initialization.

The registered file systems are `nfs_fs_type` and, when enabled, `nfs4_fs_type`.

## Control flow
Mount setup starts at `nfs_init_fs_context()`, which allocates `struct nfs_fs_context`, allocates a mount filehandle, installs defaults for new mounts, or copies current server settings for reconfiguration. The VFS then calls `parse_param` repeatedly or `parse_monolithic` for old mount APIs.

Text option parsing uses `fs_parse()` and a large switch. Boolean options set or clear `ctx->flags`; numeric options fill sizes, timeout, retransmit, cache timeout, port, NFS minor version, and connection counts; string options parse addresses, source, hostnames, protocol names, security flavors, transport security, fscache uniquifiers, and client address. Some options also transfer ownership of `param->string` into the context.

Final validation requires a source, rejects incompatible minorversion/migration combinations, checks proto address families, validates non-ANY server addresses, normalizes transport and TLS policy, selects default ports and NFSv4-specific constraints, parses the source host/export path, loads the matching NFS protocol module, and ensures `fc->fs_type` matches the selected module.

`nfs_get_tree()` validates and then calls either the module-specific `try_get_tree()` or `nfs_get_tree_common()` for internal mounts. Cleanup releases server references, protocol module references, copied strings, fscache uniquifier, mount filehandle, clone fattr, and the context itself.

## Dependencies
This file depends on the Linux fs_context and fs_parser APIs, SUNRPC transport helpers, NFS mount ABI structures, NFS protocol module selection helpers, network namespaces, key lookup for TLS certificates, and local NFS internals declared in `nfs.h` and `internal.h`.

## Integration points
The VFS integrates through `struct fs_context_operations nfs_fs_context_ops` and the two `struct file_system_type` registrations. NFS protocol modules integrate through `find_nfs_version()`, `get_nfs_version()`, `put_nfs_version()`, and `ctx->nfs_mod->rpc_ops->try_get_tree()`. Security integration appears in option parsing for `fc->security`, legacy SELinux context handling, RPC auth flavors, and xprtsec TLS key serial validation.

## Risks
Option parsing has many ownership transfers from `struct fs_parameter`; missing `param->string = NULL` after ownership transfer would cause double-free. Transport security only applies to TCP by converting to `XPRT_TRANSPORT_TCP_TLS`; using it with UDP or RDMA is rejected. Address-family validation can reject mounts when `proto=` or `mountproto=` conflicts with `addr=` or `mountaddr=`. Legacy mount parsing handles user pointers and compat layouts, so copy length checks and error exits are important. Reconfiguration contexts reuse live server state and must avoid overwriting persistent values incorrectly.

## Test/build signals
Build signals include compiling with and without `CONFIG_NFS_V4`, `CONFIG_KEYS`, and UDP support disabled. Runtime signals include successful mounts using text options, expected rejection messages for invalid protocol/address/security combinations, legacy binary NFSv2/v3 and NFSv4 mount-data compatibility, correct `/proc/filesystems` aliases for `nfs` and `nfs4`, and correct cleanup under failed mount attempts.
