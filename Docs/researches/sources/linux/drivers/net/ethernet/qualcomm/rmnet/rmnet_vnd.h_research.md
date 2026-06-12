# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/rmnet_vnd.h

## Purpose

This header declares the internal API for rmnet virtual network device setup, lifecycle, statistics fixups, MTU validation, and flow control.

## Important APIs/Data Structures

- `rmnet_vnd_setup()` configures a newly allocated virtual netdevice.
- `rmnet_vnd_newlink()` and `rmnet_vnd_dellink()` attach and detach mux endpoints.
- `rmnet_vnd_rx_fixup()`, `rmnet_vnd_tx_fixup_len()`, and `rmnet_vnd_tx_fixup()` update virtual-device accounting.
- `rmnet_vnd_do_flow_control()` stops or wakes virtual-device TX queues.
- `rmnet_vnd_validate_real_dev_mtu()` and `rmnet_vnd_update_dev_mtu()` enforce MTU consistency across real and virtual devices.

## Control Flow

- There is no executable control flow in the header.
- The declared functions are called from rmnet configuration paths, MAP command handling, and ingress/egress data paths.

## Dependencies

- Uses kernel networking types `struct net_device`, `struct sk_buff`, and `struct netlink_ext_ack`.
- Uses rmnet internal types `struct rmnet_port` and `struct rmnet_endpoint`, supplied by rmnet configuration headers in includers.
- Implemented by `rmnet_vnd.c`.

## Integration Points

- Included by `rmnet_handlers.c` for data-path stats and flow-control behavior.
- Included by `rmnet_map_command.c` for MAP command to queue-control translation.
- Included by rmnet configuration code to create and delete virtual rmnet links.

## Risks

- The prototypes encode skb and netdevice ownership expectations only by convention.
- Link lifecycle functions mutate endpoint and port state, so callers must hold the required rmnet/rtnl synchronization.
- MTU helpers depend on matching data-format headroom logic in the implementation.

## Test/Build Signals

- Build signal: rmnet implementation files should resolve all declared VND functions.
- Runtime signal: virtual rmnet creation, deletion, queue flow control, and MTU updates should call through this API without unresolved symbols or lifecycle leaks.
