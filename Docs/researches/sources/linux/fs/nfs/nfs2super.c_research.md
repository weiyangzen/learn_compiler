# Research: sources/linux/fs/nfs/nfs2super.c

## Purpose
`nfs2super.c` registers NFSv2 client support as a version-specific module. It binds the generic NFS filesystem type and superblock operations to NFSv2 RPC version and operation tables.

## Important APIs/Data Structures
- Static `struct nfs_subversion nfs_v2` is the registration record.
- `init_nfs_v2()` calls `register_nfs_version(&nfs_v2)`.
- `exit_nfs_v2()` calls `unregister_nfs_version(&nfs_v2)`.
- Module metadata declares GPL licensing and the NFSv2 client description.

## Control Flow
At module initialization, the NFSv2 subversion becomes discoverable through the generic NFS version registry. At exit, it is removed. There is no mount logic here; this file only wires version data.

## Dependencies
It depends on `internal.h` for `nfs_fs_type` and `nfs_sops`, and on `nfs.h` for the `struct nfs_subversion` contract and registration functions. The table references `nfs_version2` from `nfs2xdr.c` and `nfs_v2_clientops` from the NFSv2 procedure implementation outside this listed subset.

## Integration Points
Mount setup discovers NFSv2 through this registration. `nfs2xdr.c` supplies the protocol XDR table used by `nfs_v2.rpc_vers`.

## Risks
This file is small but central to module availability. A wrong `rpc_vers` or `rpc_ops` pointer would make NFSv2 mounts call incompatible procedures. Forgetting unregister would leave a stale version record after module exit.

## Test/Build Signals
Build signals include resolving `nfs_version2`, `nfs_v2_clientops`, `nfs_fs_type`, and `nfs_sops`. Runtime signals include successful NFSv2 mount only when the module is loaded and clean module unload after active references are gone.
