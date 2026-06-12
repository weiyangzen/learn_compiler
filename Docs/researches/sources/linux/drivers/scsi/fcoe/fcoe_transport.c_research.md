# Research: sources/linux/drivers/scsi/fcoe/fcoe_transport.c

## Purpose

`fcoe_transport.c` implements the generic libfcoe transport registry and shared helper functions. It maintains the list of attached FCoE transports, maps netdevs to the transport that created them, exposes legacy module-parameter control operations, bridges sysfs controller create/destroy to transports, provides LESB/WWN/CRC/queue helpers, and initializes/tears down libfcoe's transport and sysfs layers.

## Important APIs/Data Structures

- Global lists and locks: `fcoe_transports` protected by `ft_mutex`, and `fcoe_netdevs` protected by `fn_mutex`.
- Module parameters: `debug_logging`, `show`, `create`, `create_vn2vn`, `destroy`, `enable`, and `disable`.
- Exported helper APIs include `fcoe_link_speed_update()`, `__fcoe_get_lesb()`, `fcoe_get_lesb()`, `fcoe_ctlr_get_lesb()`, `fcoe_wwn_to_str()`, `fcoe_validate_vport_create()`, `fcoe_get_wwn()`, `fcoe_fc_crc()`, `fcoe_start_io()`, `fcoe_clean_pending_queue()`, `fcoe_check_wait_queue()`, `fcoe_queue_timer()`, `fcoe_get_paged_crc_eof()`, `fcoe_transport_attach()`, and `fcoe_transport_detach()`.
- Internal mapping helpers include `fcoe_transport_lookup()`, `fcoe_netdev_map_lookup()`, `fcoe_add_netdev_mapping()`, `fcoe_del_netdev_mapping()`, and `fcoe_if_to_netdev()`.
- Store handlers `fcoe_ctlr_create_store()` and `fcoe_ctlr_destroy_store()` support the bus-level sysfs controls from `fcoe_sysfs.c`.

## Control Flow

Libfcoe init registers a netdevice notifier, then registers the fcoe sysfs bus. Transports attach themselves using `fcoe_transport_attach()`, which inserts non-default transports before the default software transport and marks them attached. Create paths parse a netdev name, reject duplicate mappings, choose the first attached transport whose `match()` callback accepts the netdev, add or later add a mapping depending on the entry point, and call the transport's `alloc()` or `create()` callback. Destroy/enable/disable paths resolve the existing netdev mapping and delegate to the mapped transport.

The transmit pending queue helpers implement retry/backpressure around `dev_queue_xmit()`: failed packets are queued, a timer retries, `qfull` is set when queue depth exceeds the configured maximum, and cleared when it falls below the minimum. CRC helpers calculate FC frame CRC across linear and paged skb data or allocate reusable per-CPU trailer pages. LESB helpers aggregate per-CPU FC stats and netdev CRC errors into FCoE LESB fields.

On netdev unregister, the libfcoe notifier removes any netdev-to-transport mapping so later sysfs/module-parameter operations do not target a stale device.

## Dependencies

The file depends on kernel module parameters, list/mutex primitives, netdevice and ethtool APIs, CRC32, skb/page handling, and libfcoe/libfc-visible structures such as `fcoe_transport`, `fcoe_netdev_mapping`, `fcoe_port`, `fcoe_percpu_s`, `fc_lport`, `fc_vport`, and FC stats.

## Integration Points

- The software FCoE driver registers `fcoe_sw_transport`; hardware/offload FCoE transports can attach their own entries.
- `fcoe_sysfs.c` calls controller create/destroy store handlers through bus attributes.
- `fcoe.c` uses exported helpers for link speed, LESB, WWN, CRC, pending queue handling, trailer page allocation, and vport validation.
- Lower-level netdev drivers can provide WWN callbacks through `ndo_fcoe_get_wwn`.

## Risks

- Mapping lifetime must track netdev unregister and transport detach; stale mappings could call callbacks on removed devices or modules.
- Create paths differ: module-parameter create adds mapping before `ft->create()`, while sysfs allocation calls `ft->alloc()` before adding mapping. Error cleanup must account for both orders.
- Pending queue logic manually adjusts `qlen` during retries to avoid races; changes here can break backpressure or queue accounting.
- `fcoe_start_io()` clones the skb, transmits the clone, and frees the original only on success; callers must handle failed original ownership correctly.
- Link speed translation only covers the advertised modes present in this code; unknown speeds map to `FC_PORTSPEED_UNKNOWN`.

## Test/Build Signals

- Build success checks transport callback signatures, module parameter handlers, and exported symbol compatibility with `fcoe.c`.
- Runtime testing should attach/detach transports, create/destroy by module parameter and sysfs bus attributes, handle duplicate creates, and remove netdevs while mapped.
- Data tests should cover queue retry behavior after `dev_queue_xmit()` failures, CRC calculation for fragmented skbs, LESB aggregation, and vport WWPN uniqueness rejection.
