# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_hw.h

## Purpose

This header is the public hardware API surface for the Prestera driver. It defines firmware-facing enums for port modes, link modes, FEC, STP, counters, vTCAM direction, and exposes subsystem-specific hardware command wrappers implemented in `prestera_hw.c`.

## Important APIs and Data Structures

- Port/link enums define accepted frame type, MAC modes, link modes, port types, transceiver types, FEC modes, duplex, STP states, and policer types.
- `enum prestera_hw_cpu_code_cnt_t` selects drop versus trap CPU-code counters.
- `enum prestera_hw_vtcam_direction_t` selects ingress or egress vTCAM direction.
- Counter client IDs identify ingress lookup stages and egress lookup for ACL counters.
- `prestera_event_cb_t` defines hardware event callback signature.
- Switch, port, VLAN, FDB, bridge, vTCAM, counter, SPAN, router, virtual router, LPM, next-hop, event, RX/TX, LAG, trap counter, policer, flood-domain, and MDB function declarations make up the driver-internal hardware abstraction layer.

## Control Flow

Subsystems call these functions instead of building firmware commands directly. The typical flow starts with `prestera_hw_switch_init()`, then subsystem initialization calls APIs for RX/TX, counters, ACL, span, routing, and traps. Per-port creation queries info/capabilities and applies initial MTU, MAC, MAC mode, and PHY mode. Runtime netdev, switchdev, TC, ethtool, and router events call the relevant wrappers. Teardown unregisters event handlers, releases hardware objects, and calls `prestera_hw_switch_fini()`.

## Dependencies

The header includes `<linux/types.h>` and `prestera_acl.h`. It forward declares many Prestera structures to avoid full include coupling, but callers still need the owning subsystem headers for concrete object definitions.

## Integration Points

- Main driver uses switch, port, LAG, and event APIs.
- Ettool uses link, FEC, stats, and autoneg APIs.
- Devlink uses CPU-code counter API.
- ACL/flower uses vTCAM and counter APIs.
- Router uses RIF, VR, LPM, NH, and NH group APIs.
- Switchdev/bridge code uses VLAN, FDB, bridge, flood-domain, and MDB APIs.

## Risks

- This header codifies firmware enum values. Changing enum order or values without firmware coordination can break hardware behavior.
- The API is broad and subsystem-internal; misuse is possible because many functions accept raw IDs, pointers, and mode enums.
- Some APIs imply ownership contracts not encoded in types, such as creating/deleting RIFs, VRs, counters, SPAN IDs, NH groups, and flood domains.

## Test and Build Signals

- Build signal is successful compilation of all Prestera subsystems against this API.
- Firmware ABI tests should verify enum values and command wrappers remain compatible with the firmware image used by PCI probe.
- Integration tests should exercise each declared subsystem API through its higher-level kernel interface, such as ethtool, bridge, TC, devlink, and route/neighbour operations.
