# Research: sources/linux/fs/nfs/sysfs.h

## Purpose
This header declares the NFS client sysfs interface and the per-network-namespace client container used by `sysfs.c`.

## Important APIs/data structures
- `CONTAINER_ID_MAXLEN` caps the editable sysfs identifier at 64 bytes.
- `struct nfs_netns_client` contains two kobjects, a `struct net *`, and an RCU-protected identifier string.
- Declarations cover sysfs init/exit, netns setup/destroy, RPC client linking, server add/remove, and server/superblock rename helpers.

## Control flow
The header itself has no runtime control flow. It defines the cross-file contract used by NFS initialization, network namespace setup, server mounting, and RPC client exposure.

## Dependencies
Consumers must provide definitions for `struct nfs_net`, `struct net`, `struct nfs_server`, `struct rpc_clnt`, and `struct super_block` through surrounding includes.

## Integration points
`super.c` uses the server rename helpers. Network namespace code uses the netns setup/destroy functions. RPC client setup uses `nfs_sysfs_link_rpc_client`. `sysfs.c` provides all declared functions.

## Risks
Changing `struct nfs_netns_client` affects kobject lifetime and RCU identifier management. Changing `CONTAINER_ID_MAXLEN` alters userspace ABI expectations for the sysfs identifier.

## Test/build signals
Build signal is successful compilation of `sysfs.c` and NFS superblock code. Runtime signals are covered by sysfs object creation, identifier read/write, and server kobject lifecycle tests.
