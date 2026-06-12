# Research: sources/linux/net/bridge/br_private_stp.h

## Purpose

`br_private_stp.h` defines the bridge Spanning Tree Protocol private constants, BPDU representation, designated-port helper, and cross-file STP prototypes. It is the local contract between generic STP state logic, BPDU transmit/receive code, interface enable/disable code, and timer code.

## Important APIs/Data Structures

The header defines BPDU type constants `BPDU_TYPE_CONFIG` and `BPDU_TYPE_TCN`, 802.1D timer bounds for hello time, forward delay, and max age, and path cost bounds. `struct br_config_bpdu` is the in-kernel representation of a configuration BPDU, including topology-change flags, root ID, root path cost, bridge ID, port ID, message age, max age, hello time, and forward delay.

The inline `br_is_designated_port()` checks whether a port's designated bridge and designated port match the bridge's own bridge ID and the port's ID. Declared functions include root/designated selection, BPDU generation/handling, TCN handling, topology-change detection, topology-change flag updates, and BPDU send helpers.

## Control Flow

STP code uses this header to pass normalized BPDU state between wire parsing and bridge logic. `br_stp_bpdu.c` converts on-wire bytes into `struct br_config_bpdu` and calls `br_received_config_bpdu()`, or constructs wire bytes from the same structure through `br_send_config_bpdu()`. `br_stp.c` compares BPDUs against current port state, updates root/designated decisions, emits config BPDUs, and triggers topology-change handling. `br_is_designated_port()` is used throughout those decisions and assumes the bridge lock is held.

## Dependencies

This header depends on `struct net_bridge`, `struct net_bridge_port`, `bridge_id`, and `port_id`, all defined by `br_private.h` before inclusion in implementation files. Timer constants use `HZ`. BPDU send/receive logic depends on bridge STP state values and the bridge group address defined elsewhere.

## Integration Points

The header ties together `br_stp.c`, `br_stp_bpdu.c`, `br_stp_if.c`, and `br_stp_timer.c`. Netlink and sysfs do not include this header for direct userspace ABI, but they call STP setters declared in `br_private.h`, which in turn use constants and structures from this STP contract.

## Risks

The BPDU structure uses host-order integer fields and is not the wire format; callers must use the encode/decode helpers and not cast network data. The designated-port helper compares eight bytes of bridge ID and is only safe when the referenced STP fields are stable under the bridge lock. Timer bounds are protocol-specific; relaxing them in the wrong path can break 802.1D assumptions.

## Test/Build Signals

Build signals are basic bridge STP compilation. Runtime tests should enable kernel STP, observe config and TCN BPDU send/receive, change bridge and port priorities, validate timer bounds, and verify designated/root port selection. Interoperability testing with another STP bridge is useful because this header's constants and `br_config_bpdu` fields directly shape BPDU behavior.

