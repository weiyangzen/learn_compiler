# Research: sources/linux/drivers/net/dsa/rzn1_a5psw.h

## Purpose
This header defines the hardware register map, bit fields, limits, lookup-table data layout, and private driver state for the Renesas RZ/N1 A5PSW DSA driver.

## Important APIs/Data Structures
Register macros cover global switch control, port enable, VLAN verification and tag modes, management tagging, authorization, VLAN resources, pattern forwarding, lookup-table control/data, MDIO, per-port command/frame/status registers, and many statistic counters. `struct fdb_entry` is a packed hardware lookup-table entry with MAC, valid/static flags, priority, and port mask. `union lk_data` overlays low/high words with `struct fdb_entry`. `struct a5psw` is the driver-private state shared by all callbacks.

## Control Flow
The header has no executable control flow. It supports `rzn1_a5psw.c` by providing the offsets and masks used in setup, MDIO transactions, FDB lookup/write/read, VLAN resource programming, phylink port configuration, MTU checks, and ethtool statistic reads.

## Dependencies
The header includes kernel clock/debug/kernel/module/OF/platform/PCS/DSA headers. It relies on Linux bitfield helpers, ethernet address sizing, `struct phylink_pcs`, `struct dsa_switch`, `struct mii_bus`, `struct clk`, `struct net_device`, and MMIO pointer types.

## Integration Points
The constants define integration with the A5PSW DSA tagger through `A5PSW_TAG_LEN`, CPU port number, management tag fields, and port count. MDIO constants are consumed by the embedded MDIO bus implementation. PCS array sizing ties user ports to MIIC PCS handles. VLAN and lookup-table definitions are consumed by switchdev FDB/VLAN callbacks.

## Risks
Packed bitfield layout in `struct fdb_entry` is hardware-facing and compiler-layout-sensitive despite `__packed`; changes require care. The VLAN count, table entry count, CPU port index, and MTU constants are fixed hardware assumptions. Some macros have similar names for `A5PSW_LK_CTRL` and `A5PSW_LK_ADDR_CTRL` bits, so accidental use of a bit in the wrong register would be easy during maintenance.

## Test/Build Signals
Build validation is successful compilation of `rzn1_a5psw.c` with all field and type definitions. Runtime validation is indirect: correct register programming for management tagging, MDIO, FDB lookup, VLAN resources, and stats demonstrates that the offsets and masks match the hardware.
