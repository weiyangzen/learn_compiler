# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_tc.h

## Purpose
Defines TC action encoding enums used by Sparx5 VCAP offload and declares the TC dispatch APIs implemented by matchall and flower source files.

## Important APIs/Data Structures
Enums describe hardware action values: `SPX5_PORT_MASK_MODE`, `SPX5_FORWARDING_SEL`, outer tag selection, TPID selection, VID/PCP/DEI selection, inner tag selection, and inner TPID selection. Function declarations include `sparx5_port_setup_tc()`, `sparx5_tc_matchall()`, and `sparx5_tc_flower()`.

## Control Flow
No runtime control flow exists in the header. The enum values are written into VCAP action fields by `sparx5_tc_flower.c` and mirror/goto logic in TC handlers.

## Dependencies
Includes `net/flow_offload.h`, `net/pkt_cls.h`, and `linux/netdevice.h`. It depends on TC classifier and flow action structures provided by the kernel.

## Integration Points
Included by `sparx5_netdev.c`, `sparx5_tc.c`, `sparx5_tc_matchall.c`, `sparx5_tc_flower.c`, and `sparx5_mirror.c`. The enum values must match Sparx5 VCAP action encodings.

## Risks
These enums are hardware-facing constants. Reordering or changing values would silently program different VCAP behavior, such as redirecting instead of mirroring or pushing the wrong VLAN tag type.

## Test/Build Signals
Build failures catch prototype drift. Runtime signals are classifier offloads producing expected trap, redirect, mirror, VLAN pop/push/modify, and goto-chain behavior.
