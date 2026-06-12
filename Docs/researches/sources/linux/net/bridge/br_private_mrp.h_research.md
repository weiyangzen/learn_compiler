# Research: sources/linux/net/bridge/br_private_mrp.h

## Purpose

`br_private_mrp.h` defines private bridge Media Redundancy Protocol state, switchdev integration contracts, and protocol PDU layouts. It is the shared header for bridge MRP core logic, MRP netlink control, and MRP hardware offload support.

## Important APIs/Data Structures

The main runtime object is `struct br_mrp`, which tracks an MRP instance's primary, secondary, and interconnection ports; ring and interconnection IDs; priorities; ring and interconnection roles/states; transition counters; test delayed-work state; missed-test counters; sequence ID; and RCU lifetime. `enum br_mrp_hw_support` classifies offload capability as none, software-assisted, or full hardware.

Declared APIs cover MRP instance management, state/role changes, test start, switchdev add/delete and role/state/test offload, per-port switchdev state/role, ring/interconnection port-open queries, and netlink parsing/filling hooks exposed through `br_private.h`. The header also defines packed PDU header structures such as `br_mrp_tlv_hdr`, `br_mrp_common_hdr`, `br_mrp_ring_test_hdr`, `br_mrp_in_test_hdr`, `br_mrp_oui_hdr`, and `br_mrp_sub_option1_hdr`.

## Control Flow

This header does not implement algorithms, but its fields show the main flow. Userspace creates an MRP instance with ring ports, configures ring/interconnection roles and states, and starts periodic test transmission. Delayed work tracks ring and interconnection test periods, end times, missed-test counters, and monitoring mode. Switchdev calls can offload all or part of that behavior; when hardware cannot fully implement the protocol, software keeps enough state to continue or assist.

## Dependencies

The header includes `br_private.h` and UAPI MRP definitions from `<uapi/linux/mrp_bridge.h>`. It depends on bridge port references protected by RCU, delayed work, hlist membership, and packed network protocol structures. MRP itself is optional through `CONFIG_BRIDGE_MRP`; when disabled, `br_private.h` supplies stubs for high-level bridge MRP integration.

## Integration Points

`struct net_bridge` contains an `mrp_list` when MRP is enabled. `br_netlink.c` routes nested `IFLA_BRIDGE_MRP` attributes to MRP parsing and can dump MRP information through `br_mrp_fill_info()`. STP enablement checks `br_mrp_enabled()` and rejects enabling STP while MRP is already active. Switchdev integration allows bridge drivers to receive MRP instance, role, state, and test operations.

## Risks

MRP and STP both control forwarding state, so coexistence is deliberately restricted; missing that guard can create conflicting topology control. RCU port pointers and delayed work require careful cleanup when ports or instances are deleted. Hardware offload fallback semantics are subtle because `BR_MRP_SW` means hardware assists but software remains responsible for protocol progress. Packed PDU structures must match wire format exactly.

## Test/Build Signals

Build coverage requires `CONFIG_BRIDGE_MRP` and switchdev combinations. Runtime tests should add/delete MRP instances, configure ring ports and interconnection ports, change ring and interconnection roles/states, start tests, verify missed-test transitions, delete ports while MRP is configured, and attempt STP enablement while MRP is active. Offload tests should cover hardware none, software-assisted, and full hardware return paths.

