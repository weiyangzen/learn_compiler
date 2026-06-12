# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/rmnet_handlers.h

## Purpose

This header declares the rmnet packet handler entry points used by the rmnet virtual-device and lower-device configuration code.

## Important APIs/Data Structures

- `rmnet_egress_handler(struct sk_buff *skb)` handles transmit from an rmnet virtual device to its real device.
- `rmnet_rx_handler(struct sk_buff **pskb)` is the lower-device RX handler that consumes and dispatches incoming real-device packets.
- The header includes `rmnet_config.h` so endpoint and port-related types used by handler implementations are available to includers.

## Control Flow

- There is no executable control flow in this header.
- The declared RX function is expected to be installed on a real netdevice and called by the kernel RX handler path.
- The declared egress function is expected to be called from the virtual rmnet netdevice transmit operation.

## Dependencies

- Depends on Linux networking types such as `struct sk_buff` and `rx_handler_result_t`.
- Depends on rmnet configuration declarations from `rmnet_config.h`.
- The concrete behavior is implemented in `rmnet_handlers.c`.

## Integration Points

- Included by `rmnet_vnd.c` to route virtual-device TX into rmnet egress processing.
- Included by rmnet configuration code that registers or unregisters the lower-device RX handler.
- Connects the rmnet data-path implementation to the rest of the rmnet module without exposing internal helper functions.

## Risks

- Prototype drift between this header and `rmnet_handlers.c` would break compilation or registration.
- The header exposes only raw skb entry points, so ownership conventions are implicit: both handlers may consume or free skbs.
- Includers must already have the normal kernel networking context available; this header does not stand alone as a public UAPI.

## Test/Build Signals

- Build signal: any rmnet object including this header should compile with the `rmnet_rx_handler` and `rmnet_egress_handler` symbols resolved.
- Runtime signal: successful lower-device handler registration and virtual-device transmit both depend on these prototypes matching their implementations.
