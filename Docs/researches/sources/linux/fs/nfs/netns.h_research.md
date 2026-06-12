# Research: sources/linux/fs/nfs/netns.h

## Purpose
`netns.h` defines NFS-private per-network-namespace state. It is the storage contract used by NFS client lists, callback identifiers, DNS resolver cache, block layout device pipe state, and per-net RPC stats.

## Important APIs/Data Structures
- `struct bl_dev_msg` stores block-layout device reply status and major/minor values.
- `struct nfs_net` is the main per-net namespace container.
- `nfs_net_id` is the generic-netns index used with `net_generic()`.
- Under `CONFIG_NFS_V4`, `struct nfs_net` includes callback ID allocation, callback ports, minor-version callback user counts, and NFSv4 data server cache/list lock.

## Control Flow
This header has no executable flow. Consumers retrieve `struct nfs_net` with `net_generic(net, nfs_net_id)` and then use its locks/lists to coordinate NFS clients and callback state.

## Dependencies
It depends on NFSv4 constants, generic net namespace support, and SunRPC stats. Its fields rely on kernel list, IDR, mutex, waitqueue, spinlock, and procfs types.

## Integration Points
`nfs40client.c` uses `struct nfs_net` for callback identifier swapping and walking the NFS client list during trunking discovery. Other listed files carry `struct net` through mount/client setup via `internal.h`, tying mount instances to this namespace storage.

## Risks
Most fields are shared mutable state. `nfs_client_list` and `cb_ident_idr` require the documented `nfs_client_lock`. Incorrect net namespace lookup can merge clients from different namespaces or leak per-net resources. Conditional NFSv4 fields must only be accessed when compiled with matching feature support.

## Test/Build Signals
Build signals include NFS client compilation with and without `CONFIG_NFS_V4` and `CONFIG_PROC_FS`. Runtime signals include independent mounts in separate network namespaces, correct NFSv4 callback port tracking, and safe client list traversal under trunking discovery.
