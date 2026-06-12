# Research: sources/linux/fs/nfs/Kconfig

## Purpose
`fs/nfs/Kconfig` defines kernel configuration options for the NFS client, protocol versions, pNFS layouts, root-over-NFS, local caching, DNS behavior, debugging, UDP policy, and selected NFSv4.2 features.

## Important APIs/Data Structures
- Main tristate: `NFS_FS`.
- Version/options: `NFS_V2`, `NFS_V3`, `NFS_V3_ACL`, `NFS_V4`, `NFS_V4_0`, `NFS_V4_2`.
- pNFS layout tristates: `PNFS_FILE_LAYOUT`, `PNFS_BLOCK`, `PNFS_FLEXFILE_LAYOUT`.
- Integration options: `ROOT_NFS`, `NFS_FSCACHE`, `NFS_SWAP`, `NFS_USE_LEGACY_DNS`, `NFS_USE_KERNEL_DNS`, `NFS_DEBUG`, `NFS_DISABLE_UDP_SUPPORT`, `NFS_V4_2_READ_PLUS`.

## Control Flow
Kconfig has compile-time dependency and selection flow rather than runtime control flow. Selecting `NFS_FS` pulls in core dependencies such as SUNRPC/LOCKD/NFS_COMMON. Version options depend on the core or NFSv4 options. pNFS layout options default to the NFSv4 setting, with block layout additionally depending on device mapper. `NFS_FSCACHE` selects netfs and FS-Cache support. Root NFS requires built-in NFS and IP autoconfiguration.

## Dependencies
Depends on broader kernel configuration symbols including `INET`, `FILE_LOCKING`, `MULTIUSER`, `SUNRPC`, `LOCKD`, `NFS_COMMON`, `BLK_DEV_DM`, `KEYS`, `SUNRPC_BACKCHANNEL`, `SWAP`, `DNS_RESOLVER`, `SUNRPC_DEBUG`, and `SECURITY`.

## Integration Points
These symbols directly drive `fs/nfs/Makefile` object selection and subdirectory inclusion. `CONFIG_NFS_FSCACHE` connects NFS to the netfs/FS-Cache files researched in this group. `CONFIG_PNFS_BLOCK` enables the blocklayout subdirectory and module.

## Risks
Defaults enable NFSv3 and pNFS layouts in ways that follow parent symbols, so dependency changes can alter build coverage broadly. `NFS_DISABLE_UDP_SUPPORT` defaults to enabled, affecting legacy deployments. `NFS_FSCACHE` is a bool tied to `NFS_FS` and selects support libraries, increasing compile/runtime surface when enabled.

## Test/Build Signals
Build signals are generated `.config` combinations and resulting objects: `nfs.o`, `nfsv2.o`, `nfsv3.o`, `nfsv4.o`, and layout submodules. Useful validation includes allmodconfig/allyesconfig NFS builds, root-NFS built-in configs, NFS_FSCACHE configs, and `PNFS_BLOCK` configs with `BLK_DEV_DM`.
