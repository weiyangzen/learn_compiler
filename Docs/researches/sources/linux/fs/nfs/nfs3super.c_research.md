# Research: sources/linux/fs/nfs/nfs3super.c

## Purpose
`nfs3super.c` registers NFSv3 client support as a version-specific module. It binds generic NFS filesystem and superblock operations to the NFSv3 RPC version and client operation table.

## Important APIs/Data Structures
- Global `struct nfs_subversion nfs_v3` is exported for NFSv3 clients and pNFS data-server setup.
- `init_nfs_v3()` registers the version.
- `exit_nfs_v3()` unregisters the version.
- Module metadata identifies NFSv3 client support and GPL licensing.

## Control Flow
Module initialization calls `register_nfs_version(&nfs_v3)`, making NFSv3 discoverable. Module exit removes it from the registry. The actual mount, RPC, and server behavior is delegated through the function tables referenced in `nfs_v3`.

## Dependencies
It depends on `internal.h` for `nfs_fs_type` and `nfs_sops`, `nfs3_fs.h` for NFSv3 declarations, and `nfs.h` for the subversion registry. It references `nfs_version3` from `nfs3xdr.c` and `nfs_v3_clientops` from `nfs3proc.c`.

## Integration Points
Mount setup and pNFS data-server setup use `nfs_v3` as the version identity. `nfs3client.c` places `&nfs_v3` into `nfs_client_initdata` for data-server clients.

## Risks
A stale or incorrectly initialized `nfs_v3` record would make all NFSv3 mounts use incompatible RPC tables or operation hooks. Registration lifetime must match module references held by mount contexts.

## Test/Build Signals
Build signals include successful linkage of `nfs_version3`, `nfs_v3_clientops`, `nfs_fs_type`, and `nfs_sops`. Runtime signals include successful NFSv3 mount only after registration, pNFS data-server client creation with `nfs_v3`, and clean unload after unregistration.
