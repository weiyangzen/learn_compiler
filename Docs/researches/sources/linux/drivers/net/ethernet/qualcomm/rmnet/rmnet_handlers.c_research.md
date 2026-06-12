# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/rmnet_handlers.c

## Purpose

This file implements the rmnet packet ingress and egress handlers. It receives packets from a lower "real" netdevice, decodes rmnet MAP framing and mux IDs, delivers data to virtual rmnet devices or bridge peers, and wraps outgoing virtual-device traffic in MAP headers before queuing it to the real device.

## Important APIs/Data Structures

- `rmnet_rx_handler()` is the registered RX handler for the lower device and consumes packets after dispatching them to virtual-device or bridge mode.
- `rmnet_egress_handler()` is called by the virtual rmnet device transmit path and converts a virtual skb back to real-device MAP traffic.
- `rmnet_map_ingress_handler()` and `__rmnet_map_ingress_handler()` parse MAP headers, command flags, padding, mux IDs, deaggregation, checksum metadata, and packet protocol.
- `rmnet_map_egress_handler()` reserves headroom, adds uplink checksum metadata, adds a MAP header, sets the mux ID, and optionally sends packets through uplink aggregation.
- `rmnet_deliver_skb()` prepares skb headers, updates virtual-device RX accounting through `rmnet_vnd_rx_fixup()`, and submits to GRO cells.

## Control Flow

- Ingress starts at `rmnet_rx_handler()`, which linearizes the skb, ignores loopback packets, finds the `rmnet_port`, and switches on `port->rmnet_mode`.
- In virtual-device mode, `rmnet_map_ingress_handler()` handles optional Ethernet headroom restoration, deaggregates if configured, and sends each MAP frame to `__rmnet_map_ingress_handler()`.
- `__rmnet_map_ingress_handler()` sends MAP command frames to `rmnet_map_command()` when command handling is enabled; data frames use `mux_id` to find an endpoint, pull MAP/checksum headers, set IP protocol, trim padding/trailers, and deliver to the endpoint virtual device.
- In bridge mode, `rmnet_bridge_handler()` restores a MAC header when present, swaps `skb->dev` to `port->bridge_ep`, and calls `dev_queue_xmit()`.
- Egress begins at `rmnet_egress_handler()`, which switches `skb->dev` from virtual rmnet to the real device, obtains mux ID from `rmnet_priv`, calls `rmnet_map_egress_handler()`, updates TX stats when the packet is ready or aggregated, and finally queues it to the real device.

## Dependencies

- Internal rmnet headers provide port, endpoint, MAP, and virtual-device helpers: `rmnet_config.h`, `rmnet_vnd.h`, `rmnet_map.h`, `rmnet_private.h`, and `rmnet_handlers.h`.
- Kernel networking APIs used here include `rx_handler_result_t`, `skb_linearize()`, `skb_pull()`, `skb_trim()`, `skb_cow_head()`, `dev_queue_xmit()`, `gro_cells_receive()`, `sk_pacing_shift_update()`, and per-CPU stats updates.
- MAP constants and structures come from the rmnet MAP support headers and `<linux/if_rmnet.h>` via `rmnet_map.h`.

## Integration Points

- Called from the rmnet config/link layer when a real device is configured with an RX handler.
- Called by `rmnet_vnd.c` from the virtual netdevice `.ndo_start_xmit` implementation.
- Integrates with `rmnet_map_data.c` for MAP header insertion, deaggregation, checksum metadata, next-header processing, and uplink aggregation.
- Integrates with `rmnet_map_command.c` for flow-control command frames.
- Updates virtual-device statistics via `rmnet_vnd_rx_fixup()`, `rmnet_vnd_tx_fixup()`, and `rmnet_vnd_tx_fixup_len()`.

## Risks

- `skb_linearize()` and `skb_cow_head()` failures lead to drops; callers only see stats increments or consumed RX handlers.
- MAP length and padding handling must stay consistent with checksum trailers and v5 next-header metadata or packets can be trimmed incorrectly.
- Invalid mux IDs or missing endpoints are silently dropped, which is correct for data path safety but can make configuration issues hard to diagnose.
- The egress aggregation path returns `-EINPROGRESS` to signal ownership transfer; changing that contract risks double-free or missed TX accounting.
- Bridge mode bypasses virtual rmnet delivery and queues directly to another device, so skb header state must remain valid.

## Test/Build Signals

- Build signal: this file must compile with rmnet config, MAP, and VND declarations in scope.
- Runtime ingress signal: real-device RX should create virtual-device packets with `ETH_P_IP`, `ETH_P_IPV6`, or `ETH_P_MAP` protocols and visible RX stats.
- Runtime egress signal: virtual-device transmit should produce MAP-framed traffic on the real device with the configured mux ID.
- Feature signals: enable ingress deaggregation, MAP checksum v4/v5, MAP command handling, bridge mode, and uplink aggregation to cover the main branches.
