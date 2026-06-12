# Research: sources/linux/fs/nfs/sysfs.c

## Purpose
This file builds the NFS client's sysfs model under `/sys/fs/nfs`. It creates per-network-namespace client objects, per-server objects, shutdown controls, optional NFSv4 implementation ID attributes, optional LOCALIO status, and symlinks to RPC clients.

## Important APIs/data structures
- `nfs_sysfs_init` and `nfs_sysfs_exit` manage the top-level `nfs` kset.
- `struct nfs_netns_client` stores kobjects for namespace and client identifier state.
- `nfs_netns_sysfs_setup` and `nfs_netns_sysfs_destroy` attach sysfs objects to `struct nfs_net`.
- `nfs_sysfs_add_server`, `nfs_sysfs_remove_server`, and rename helpers manage `struct nfs_server::kobj`.
- `shutdown_store` marks a server shutdown and cancels RPC/NLM activity.

## Control flow
Initialization allocates/registers the kset under `fs_kobj`. Per-net setup creates `net/nfs_client` kobjects with an editable `identifier`. Server setup creates `server-%d`, adds `shutdown`, then optional `implid_domain`, `implid_name`, and `localio`. When a superblock is filled, the server kobject is renamed to the superblock ID; on kill it is renamed back. Writing `1` to `shutdown` marks the server, cancels its RPC clients, shuts down NLM if present, and shuts down the shared `nfs_client` once all attached superblocks are marked shutdown.

## Dependencies
The file depends on kobject/kset/sysfs APIs, network namespace sysfs namespacing, RCU for identifier strings and client lists, SunRPC task cancellation, lockd shutdown hooks, NFSv4 implementation ID state, and optional LOCALIO state.

## Integration points
`super.c` calls the rename helpers during mount and teardown. Net namespace setup/exit code calls the netns setup and destroy functions. RPC client creation calls `nfs_sysfs_link_rpc_client`. Userspace can identify or shut down NFS client/server objects through sysfs.

## Risks
Kobject lifetime is subtle: some releases free containing structures while the server release is intentionally no-op. The `identifier` string is RCU-protected and must synchronize before freeing old storage. Shutdown is global to a server and can inject `-EIO` into outstanding work. Optional attributes must respect namespace scoping.

## Test/build signals
Build coverage follows NFS client sysfs support with optional `CONFIG_NFS_V4` and `CONFIG_NFS_LOCALIO`. Runtime validation should check `/sys/fs/nfs` creation, per-net `identifier` read/write with newline stripping and 64-byte cap, server kobject renames on mount/unmount, RPC client symlinks, shutdown behavior, and optional NFSv4/LOCALIO attributes.
