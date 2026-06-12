# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/rmnet_map.h

## Purpose

This header defines the rmnet MAP command structure, command constants, padding constants, and prototypes for MAP framing, checksum, deaggregation, and uplink aggregation helpers.

## Important APIs/Data Structures

- `struct rmnet_map_control_command` models the control payload after a MAP header, including `command_name`, `cmd_type`, `transaction_id`, and flow-control fields.
- `enum rmnet_map_commands` defines supported command names for flow enable and flow disable plus unknown/length sentinels.
- `RMNET_MAP_COMMAND_REQUEST`, `ACK`, `UNSUPPORTED`, and `INVALID` define command response types.
- `rmnet_map_add_map_header()`, `rmnet_map_deaggregate()`, `rmnet_map_command()`, checksum helpers, v5 next-header processing, and aggregation helpers form the internal MAP API.

## Control Flow

- There is no executable control flow in the header.
- In normal data flow, `rmnet_handlers.c` calls these prototypes to add or strip MAP framing, route command packets, and use checksum metadata.
- Uplink aggregation is initialized and updated by port setup paths and used from the egress data path.

## Dependencies

- Includes `<linux/if_rmnet.h>` for MAP wire-format structures and rmnet data-format flags.
- Uses kernel networking types `struct sk_buff` and `struct net_device`.
- Uses rmnet internal types `struct rmnet_port`, which are declared in rmnet configuration headers included by users of this header.

## Integration Points

- Implemented across `rmnet_map_data.c` and `rmnet_map_command.c`.
- Consumed by `rmnet_handlers.c` for ingress and egress packet processing.
- Consumed by `rmnet_vnd.c` for headroom/MTU decisions and ethtool coalescing configuration through aggregation update helpers.

## Risks

- `struct rmnet_map_control_command` is wire-format-sensitive; bitfield layout and alignment must match the expected MAP command protocol.
- Command constants and response types are shared between parser and responder code, so changes require coordinated updates.
- API callers rely on skb ownership conventions that are not encoded in the prototypes.

## Test/Build Signals

- Build signal: all rmnet MAP users should compile against these prototypes without duplicate or missing declarations.
- Protocol signal: flow-control MAP command frames should decode to the expected command enum and response type.
- Data-path signal: checksum, next-header, deaggregation, and aggregation features should link to `rmnet_map_data.c` implementations.
