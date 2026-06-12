# Research: sources/linux/fs/nfs/nfs3client.c

## Purpose
`nfs3client.c` provides NFSv3 client/server construction helpers. It optionally creates the NFSACL auxiliary RPC client, clones ACL state for submounts, and creates NFSv3 pNFS data-server clients.

## Important APIs/Data Structures
- `nfsacl_program` defines the NFSACL RPC program when `CONFIG_NFS_V3_ACL` is enabled.
- `nfs_init_server_aclclient()` binds the ACL program to a server RPC client and sets `NFS_CAP_ACLS`.
- `nfs3_create_server()` wraps generic `nfs_create_server()` and initializes ACL support.
- `nfs3_clone_server()` wraps generic cloning and initializes ACL support on clones.
- `nfs3_set_ds_client()` creates or finds an NFSv3 data-server `nfs_client` for pNFS.

## Control Flow
Server creation delegates to generic creation, then binds the NFSACL program unless the mount has `NFS_MOUNT_NOACL` or RPC binding fails. Data-server setup derives timeout and identity fields from the metadata server, builds `nfs_client_initdata` with `nfs_v3`, maps transport security for TCP-TLS fallback, inherits `nconnect` for supported transports, sets data-server/noresvport/net-unreach flags, initializes timeouts, and calls `nfs_get_client()`.

## Dependencies
The file depends on generic NFS client/server helpers from `internal.h`, the NFSv3 subversion from `nfs3_fs.h`/`nfs3super.c`, NFSACL version data from `nfs3xdr.c`, network address formatting, and RPC transport security constants.

## Integration Points
`nfs_v3_clientops` points `.create_server` and `.clone_server` to this file. `nfs3_set_ds_client()` is declared in `internal.h` for pNFS layouts. ACL RPC clients are consumed by `nfs3acl.c`.

## Risks
ACL support is optimistic after successful RPC program binding; server operation failures later may disable capability. Data-server setup uses a stack hostname buffer only during `nfs_get_client()`, so that API must copy or consume synchronously. Transport fallback from TCP-TLS to TCP depends on metadata server security policy.

## Test/Build Signals
Runtime signals include NFSv3 mounts with and without ACL support, submount cloning preserving ACL capability, pNFS data-server client reuse, TCP/TCP-TLS/RDMA transport selection, and noresvport propagation. Build signals include successful compilation with `CONFIG_NFS_V3_ACL` both enabled and disabled.
