# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/rmnet_private.h

## Purpose

This private header centralizes small rmnet constants used by the data path and virtual netdevice setup.

## Important APIs/Data Structures

- `RMNET_MAX_PACKET_SIZE` defines the upper MTU/packet-size bound used by virtual devices.
- `RMNET_DFLT_PACKET_SIZE` is the default virtual rmnet MTU.
- `RMNET_NEEDED_HEADROOM` and `RMNET_TX_QUEUE_LEN` define virtual-device setup defaults.
- `RMNET_EPMODE_VND` and `RMNET_EPMODE_BRIDGE` encode endpoint modes for virtual-device delivery or direct bridge forwarding.

## Control Flow

- There is no executable control flow in this header.
- The endpoint mode constants are used by packet handlers to choose whether ingress traffic is delivered to a virtual rmnet device or forwarded to another netdevice.

## Dependencies

- This header has no external includes and only defines constants.
- It is consumed by rmnet handler, MAP, and VND implementation files.

## Integration Points

- `rmnet_vnd.c` uses packet size, headroom, queue length, and MTU defaults during netdevice setup and MTU validation.
- `rmnet_handlers.c` switches on `RMNET_EPMODE_VND` and `RMNET_EPMODE_BRIDGE` for ingress dispatch.
- `rmnet_map_data.c` uses the constants as part of MAP packet sizing behavior.

## Risks

- Changing packet-size limits can alter virtual-device MTU validation and real-device headroom assumptions.
- Endpoint mode values are private constants but must remain consistent with configuration code that stores `port->rmnet_mode`.
- Headroom defaults must remain sufficient for the MAP headers used by enabled data formats.

## Test/Build Signals

- Build signal: rmnet implementation files should compile with these constants included.
- Runtime signal: virtual rmnet devices should default to MTU 1500, raw-IP setup, needed headroom, and TX queue length expected by `rmnet_vnd_setup()`.
- Mode signal: configured VND and bridge endpoints should take distinct ingress paths in `rmnet_rx_handler()`.
