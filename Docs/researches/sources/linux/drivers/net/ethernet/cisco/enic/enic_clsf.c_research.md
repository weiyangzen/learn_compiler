# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_clsf.c

## Purpose
This file implements enic classifier and accelerated receive flow steering support. It adds and deletes IPv4 TCP/UDP five-tuple filters in hardware, maintains the driver's RFS filter hash table, exposes filter lookup, and expires stale RFS filters when `CONFIG_RFS_ACCEL` is enabled.

## Important APIs/data structures
The primary APIs are `enic_addfltr_5t`, `enic_delfltr`, `enic_rfs_flw_tbl_init`, `enic_rfs_flw_tbl_free`, `htbl_fltr_search`, optional `enic_flow_may_expire`, and optional `enic_rx_flow_steer`. The key data structures are `struct filter` passed to `vnic_dev_classifier`, `struct flow_keys`, and the RFS structures declared in `enic.h`: `struct enic_rfs_fltr_node` and `struct enic_rfs_flw_tbl`.

## Control flow
`enic_addfltr_5t` accepts only TCP or UDP IPv4 flow keys, converts network-order addresses/ports to the classifier format, locks `devcmd_lock`, and issues `CLSF_ADD`. `enic_delfltr` locks the same device-command path and issues `CLSF_DEL`.

`enic_rfs_flw_tbl_init` initializes the hash buckets and free count from `enic->config.num_arfs`. `enic_rfs_flw_tbl_free` stops the timer, walks all buckets under lock, deletes hardware filters, removes nodes, frees memory, and restores free count. Under RFS acceleration, `enic_rx_flow_steer` dissects skb flow keys, rejects unsupported protocols, hashes into the table, updates existing filters when the target RX queue changes, or allocates/adds a new hardware filter. `enic_flow_may_expire` periodically scans a bounded number of buckets, asks the networking stack whether flows may expire, deletes stale hardware filters, and rearms the timer.

## Dependencies
This file depends on Linux flow dissector, skb, netdevice, hlist, timer, and IP protocol definitions. It depends on `enic_res.h` for classifier data formats and on `enic.h`/`enic_clsf.h` for state and prototypes. Device-command serialization is shared with `enic_dev.c` through `enic->devcmd_lock`.

## Integration points
`enic_main.c` initializes and frees the RFS table, wires `enic_rx_flow_steer` into netdev operations under `CONFIG_RFS_ACCEL`, and exposes classifier rules through ethtool helpers in `enic_ethtool.c`. Hardware filter IDs returned by `vnic_dev_classifier` are stored as ethtool rule locations.

## Risks
The RFS table and hardware classifier free count must stay consistent across add/delete failure paths. Updating an existing flow can briefly create duplicate or missing filters, and the code documents possible out-of-order packets when a filter is deleted before its replacement is active. `htbl_fltr_search` scans all buckets and must be called under appropriate locking by users. Only IPv4 TCP/UDP is supported; other flows return protocol errors.

## Test/build signals
Build signals include successful compilation with and without `CONFIG_RFS_ACCEL`. Runtime signals include successful `ndo_rx_flow_steer` calls for IPv4 TCP/UDP, ethtool RX NFC rule visibility, hardware classifier add/delete status, decreasing/increasing `rfs_h.free`, and timer-driven cleanup without leaked nodes.
