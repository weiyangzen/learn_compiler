# Research: sources/linux/net/batman-adv/bat_v_elp.h

## Purpose
`bat_v_elp.h` declares the BATMAN V ELP interface lifecycle and receive-handler APIs used by BATMAN V integration code.

## Important APIs/Data Structures
It declares `batadv_v_elp_iface_enable`, `batadv_v_elp_iface_disable`, `batadv_v_elp_iface_activate`, `batadv_v_elp_primary_iface_set`, and `batadv_v_elp_packet_recv`. These operate on `struct batadv_hard_iface` and `struct sk_buff`.

## Control Flow
The header has no executable logic. `bat_v.c` calls these functions during interface enable/disable/activation and primary-interface changes, and registers the packet receive function for `BATADV_ELP`.

## Dependencies
It includes `main.h` for BATMAN-adv hard-interface definitions and `linux/skbuff.h` for the packet receive signature.

## Integration Points
`bat_v_elp.c` implements the functions. `bat_v.c` coordinates ELP with OGMv2 and algorithm registration. Packet receive registration connects this API to the BATMAN-adv management frame dispatcher.

## Risks
This header is compiled only as part of BATMAN V objects, so it does not provide stubs. Prototype changes must remain synchronized with `bat_v.c` and `bat_v_elp.c`.

## Test/Build Signals
Build with `CONFIG_BATMAN_ADV_BATMAN_V=y` should link ELP APIs into `batman-adv.o`. Runtime signals include ELP handler registration and successful interface lifecycle calls through BATMAN V ops.
