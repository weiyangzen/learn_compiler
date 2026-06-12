# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/rmnet_map_command.c

## Purpose

This file handles rmnet MAP command packets, currently flow-enable and flow-disable commands, and sends ACK responses for successfully applied flow-control requests.

## Important APIs/Data Structures

- `rmnet_map_command()` is the external entry point for MAP command frames.
- `rmnet_map_do_flow_control()` decodes the MAP mux ID, finds the matching endpoint, and applies queue flow control to the virtual rmnet device.
- `rmnet_map_send_ack()` mutates the command packet into an ACK response and transmits it on the underlying device.
- `struct rmnet_map_header`, `struct rmnet_map_control_command`, `struct rmnet_port`, and `struct rmnet_endpoint` carry the command packet and endpoint context.

## Control Flow

- `rmnet_map_command()` reads the command payload immediately after the MAP header.
- Flow-enable and flow-disable command names call `rmnet_map_do_flow_control()` with `enable` set to `1` or `0`.
- `rmnet_map_do_flow_control()` validates the mux ID, looks up the endpoint, and calls `rmnet_vnd_do_flow_control()` on the endpoint virtual device.
- Unsupported commands free the skb and report `RMNET_MAP_COMMAND_UNSUPPORTED`; successful flow-control commands return `RMNET_MAP_COMMAND_ACK`.
- ACK responses are sent by trimming a downlink checksum trailer when necessary, setting `ETH_P_MAP`, changing the command type, and calling the device `ndo_start_xmit()` under `netif_tx_lock()`.

## Dependencies

- Depends on rmnet endpoint lookup and data-format flags from `rmnet_config.h`.
- Depends on MAP command definitions from `rmnet_map.h`.
- Depends on virtual-device flow-control behavior from `rmnet_vnd.h`.
- Uses kernel network transmit APIs and skb ownership primitives.

## Integration Points

- Called from `rmnet_handlers.c` when an ingress MAP frame has `MAP_CMD_FLAG` and command handling is enabled.
- Controls virtual rmnet TX queues through `rmnet_vnd_do_flow_control()`.
- Sends command ACKs directly through the real device's `ndo_start_xmit` rather than through the normal egress handler.

## Risks

- Invalid mux IDs and missing endpoints consume/free the skb without ACK, so peer behavior depends on silent drop semantics.
- Only ACK responses are sent; unsupported paths free the skb and do not emit an explicit NACK from this implementation.
- `rmnet_map_send_ack()` directly invokes `ndo_start_xmit()` and assumes the skb still belongs to the command responder.
- Checksum-trailer trimming is conditional on ingress checksum v4 flags; mismatched data-format settings can produce malformed ACK frames.

## Test/Build Signals

- Build signal: `rmnet_map_command()` must link with the MAP data path and VND flow-control implementation.
- Runtime signal: MAP flow-disable should stop the target virtual rmnet TX queue, and flow-enable should wake it.
- Packet signal: successful commands should produce MAP ACK frames with `cmd_type` set to ACK.
- Negative signal: unsupported command names should be consumed without crashing or leaking skbs.
