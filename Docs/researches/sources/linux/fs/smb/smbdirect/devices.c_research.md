# Research: sources/linux/fs/smb/smbdirect/devices.c

## Purpose
Tracks RDMA devices that can support SMB Direct, logs their relevant capabilities, and exposes a netdev-to-RDMA-capability query used by upper networking/SMB code to decide whether SMB Direct is possible on an interface.

## Important APIs/data structures
- `smbdirect_devices_init()` and `smbdirect_devices_exit()` register and unregister an `ib_client`.
- `smbdirect_netdev_rdma_capable_node_type()` is the exported capability query for a `struct net_device`.
- `struct smbdirect_device` stores an RDMA device pointer plus a cached device name in `smbdirect_globals.devices.list`.
- `smbdirect_ib_client_add()`, `remove()`, and `rename()` maintain the global device list.

## Control flow
On IB device add, the code verifies FRWR support and accepts only `RDMA_NODE_IB_CA` and `RDMA_NODE_RNIC`. It logs device and per-port attributes, allocates a `struct smbdirect_device`, caches the name, and appends it to the global list under a write lock. Remove and rename callbacks locate the tracked entry under the same lock, then delete/free it or update the cached name.

`smbdirect_netdev_rdma_capable_node_type()` first searches tracked devices and ports for a netdev match. If not found, it falls back to `ib_device_get_by_netdev()`. It also checks bridge/VLAN lower devices and treats `ARPHRD_INFINIBAND` netdevs as IB-capable. The return is `RDMA_NODE_UNSPECIFIED` for unsupported interfaces, `RDMA_NODE_RNIC` for iWARP, or `RDMA_NODE_IB_CA` for InfiniBand/RoCE-style devices.

## Dependencies
The file depends on `internal.h` for global state and FRWR helper declarations. It uses RDMA device/client APIs, RDMA protocol helpers, `net_device` traversal helpers, bridge/VLAN flags, and reader/writer locks.

## Integration points
`main.c` calls init and exit during module load/unload. Connect and listen paths independently verify FRWR/device policy on the chosen RDMA CM device; this file provides broader discovery and netdev capability reporting. The global `smbdirect_globals.devices` list is shared through `internal.h`.

## Risks
The device list is a cache around dynamic RDMA device lifetime; remove and rename must stay synchronized with users that scan the list. Netdev matching depends on `ib_device_get_netdev()` references being released with `dev_put()`, which this code does on all inspected ports. Bridge/VLAN handling only checks lower devices one level through `netdev_for_each_lower_dev()`. Capability detection is intentionally conservative because SMB Direct requires FRWR.

## Test/build signals
Build signals include RDMA client callback prototypes, netdev helper availability, and ARPHRD constants. Runtime validation should cover adding/removing/renaming RDMA devices, FRWR-unsupported devices being ignored, RoCE/IB/iWARP ports, direct netdev lookup, bridge/VLAN lower-device lookup, IPoIB fallback, and module unload with devices still present.
