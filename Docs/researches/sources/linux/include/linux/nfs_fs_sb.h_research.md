# Research: sources/linux/include/linux/nfs_fs_sb.h

## Purpose
Defines NFS client and per-superblock server state used to share RPC clients, mount options, capabilities, NFSv4 state, pNFS metadata, delegation tracking, localio data, and sysfs/RCU lifetime.

## Important APIs/Data Structures
`nfs_client` identifies shared client state, server address/hostname/security, RPC client, transport policy, NFSv4 clientid/session/lease/idmap/callback state, network namespace, and optional LOCALIO state. `nfs_server` stores per-mount RPC clients, I/O stats, writeback congestion, mount flags/options, read/write sizes, attribute cache timeouts, server capabilities, fsid, fscache, NFSv4 attribute masks, pNFS layout driver, state owners, delegations, migration state, mountd details, XDR sizing, credentials, and kobject/RCU lifetime. Capability and mount flag macros define supported features and policies.

## Control Flow
Mount setup builds or shares an `nfs_client`, creates an `nfs_server`, probes capabilities, configures RPC clients and sizes, then VFS operations consult this state for protocol ops, caching, delegation, layout, and writeback decisions.

## Dependencies
Depends on list, backing device, IDR, wait queues, NFS XDR, SUNRPC transports, localio, atomic/refcount types, and many NFSv4 forward declarations.

## Integration Points
Connects superblocks to shared NFS clients, SUNRPC transports, NLM, fscache, pNFS, localio, delegations, sysfs, and migration/state recovery.

## Risks
Many fields are protected by specific locks or RCU; misuse can race with unmount, migration, or delegation return. Mount and capability flags are bit-sensitive. Shared client reference counts must be balanced across superblocks.

## Test/Build Signals
Build NFSv2/v3/v4, pNFS, fscache, and localio variants. Tests should cover multi-mount client sharing, unmount teardown, capability probing, delegation tracking, migration flags, writeback congestion, and namespace cleanup.
