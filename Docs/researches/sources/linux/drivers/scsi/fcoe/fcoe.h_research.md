# Research: sources/linux/drivers/scsi/fcoe/fcoe.h

## Purpose

`fcoe.h` is the local header for the software FCoE driver. It defines driver constants, debug logging helpers, the per-netdev `struct fcoe_interface`, address-conversion helpers between the interface and embedded FIP controller, and a helper to recover the `net_device` from a libfc local port.

## Important APIs/Data Structures

- Constants define queue depths, byte conversion, version/name/vendor strings, target/LUN limits, outstanding command limits, and software FCoE XID bounds.
- `fcoe_debug_logging`, `FCOE_LOGGING`, `FCOE_NETDEV_LOGGING`, `FCOE_CHECK_LOGGING()`, `FCOE_DBG()`, and `FCOE_NETDEV_DBG()` provide conditional logging used by `fcoe.c`.
- `struct fcoe_interface` stores list linkage, the FCoE netdev, the underlying real netdev, packet handlers for FCoE/FIP/FIP-VLAN, an offload exchange manager, a removal flag, and the FCoE packet priority.
- `fcoe_to_ctlr()` and `fcoe_from_ctlr()` encode the allocation layout used in `fcoe.c`, where a `struct fcoe_ctlr` is immediately followed by `struct fcoe_interface`.
- `fcoe_netdev()` walks from `fc_lport` private data through `struct fcoe_port` to the owning `fcoe_interface` and returns its netdev.

## Control Flow

The header has no standalone runtime flow. Its macros and inline helper are used throughout `fcoe.c`: creation allocates controller-plus-interface storage, packet and lifecycle paths recover the peer object through pointer arithmetic, and most netdev operations use `fcoe_netdev(lport)` to avoid storing another netdev pointer in libfc state.

## Dependencies

The header includes skb and kthread kernel headers and relies on types supplied by the FCoE/libfc stack in users of the header: `struct net_device`, `struct packet_type`, `struct fc_exch_mgr`, `struct fc_lport`, and `struct fcoe_port`.

## Integration Points

- Shared only by the local software FCoE implementation, primarily `fcoe.c`.
- Couples the software driver to libfcoe's `struct fcoe_ctlr` through the adjacent allocation convention.
- Couples libfc local-port private storage to the netdev-specific driver state through `fcoe_netdev()`.

## Risks

- `fcoe_to_ctlr()` and `fcoe_from_ctlr()` depend on exact allocation layout; using them on separately allocated objects would produce invalid pointers.
- `fcoe_netdev()` assumes `lport_priv(lport)` is a valid `struct fcoe_port` whose `priv` is a valid `struct fcoe_interface`; misuse by another transport would corrupt memory.
- Logging macros evaluate `netdev->name`, so callers must pass valid netdev pointers when netdev logging is enabled.

## Test/Build Signals

- Build success confirms all users see compatible declarations for `struct fcoe_interface` and pointer conversion macros.
- Runtime validation is indirect: successful FCoE creation, RX/TX, and teardown indicate that controller/interface pointer arithmetic and `fcoe_netdev()` mappings are correct.
