# Research: sources/linux/drivers/tty/ipwireless/network.h

## Purpose

`network.h` declares the IPWireless network-layer interface shared between the hardware, tty, and PCMCIA setup code. It defines hardware channel numbers and the functions used to create, destroy, associate, and drive the PPP/network bridge.

## Important APIs/Data Structures

- Channel constants:
  - `IPW_CHANNEL_RAS` for PPP/RAS data.
  - `IPW_CHANNEL_DIALLER` for modem/dialler tty traffic.
  - `IPW_CHANNEL_CONSOLE` for console/monitor traffic.
  - `NO_OF_IPW_CHANNELS` as the association table bound.
- Opaque types: `struct ipw_network`, `struct ipw_tty`, and `struct ipw_hardware`.
- Packet/control ingress APIs: `ipwireless_network_packet_received()` and `ipwireless_network_notify_control_line_change()`.
- Lifetime APIs: `ipwireless_network_create()` and `ipwireless_network_free()`.
- TTY association APIs: `ipwireless_associate_network_tty()` and `ipwireless_disassociate_network_ttys()`.
- PPP state APIs: `ipwireless_ppp_open()`, `ipwireless_ppp_close()`, `ipwireless_ppp_channel_index()`, `ipwireless_ppp_unit_number()`, and `ipwireless_ppp_mru()`.

## Control Flow

The header itself has no executable flow. It formalizes the order used by the implementation: create a network for a hardware object, associate tty endpoints to channels, accept packet/control callbacks from hardware, open or close PPP as the modem tty opens/closes, and finally free the network after tty disassociation.

## Dependencies

- Requires Linux type definitions.
- Depends on internal opaque IPWireless hardware and tty objects, avoiding direct exposure of their structures.

## Integration Points

- `main.c` uses the create/free APIs around card attach/detach.
- `tty.c` uses the association APIs and PPP query/open/close APIs.
- The hardware layer is expected to call the packet and control-line notification APIs after `ipwireless_associate_network()` has bound a network object.

## Risks

- `NO_OF_IPW_CHANNELS` must remain consistent with the hardware layer's channel numbering; `network.c` indexes arrays directly with `channel_idx`.
- Callers must pass valid channel indexes; the header contract does not expose bounds-checking behavior.
- PPP helper return values use `-1` for absent channels, which tty ioctl code maps to `-ENODEV`.

## Test/Build Signals

- Successful compile of `main.c`, `network.c`, and `tty.c` validates the declared internal API.
- Runtime validation should include channel association/disassociation for dialler, RAS, and monitor tty paths.
