# Research: sources/linux/drivers/net/dsa/microchip/ksz9477_reg.h

## Purpose

`ksz9477_reg.h` is the KSZ9477-family register map and bitfield definition header. It names global and per-port register offsets, chip/family IDs, interrupt bits, VLAN/ALU/HSR/PTP/PHY/SGMII/ACL/MRI/QM/shaper fields, and compatibility aliases used by `ksz9477.c`, `ksz9477_acl.c`, and other KSZ common code.

## Important APIs and Data Structures

- The file defines macros rather than functions or structs. The most important address macro is `PORT_CTRL_ADDR(port, addr)`, which maps a per-port offset into the chip register address space by ORing `((port + 1) << 12)`.
- Chip identity macros include `FAMILY_ID_*`, `CHIP_ID_*`, `SW_*` package/capability encodings, and `SWITCH_REVISION_*`.
- Global operation and lookup definitions cover `REG_SW_OPERATION`, `SW_RESET`, `REG_SW_MTU__2`, `REG_SW_LUE_CTRL_*`, ageing fields, reserved multicast enablement, flush options, MAC controls, queue manager controls, and interrupt masks.
- VLAN and ALU definitions cover `REG_SW_VLAN_ENTRY*`, `VLAN_VALID`, `VLAN_START`, `VLAN_READ`, `VLAN_WRITE`, `REG_SW_ALU_*`, `ALU_START`, `ALU_VALID`, `ALU_READ`, `ALU_WRITE`, `ALU_SEARCH`, static ALU controls, and ALU value bitfields for static-valid, override, FID, MAC, and port map.
- HSR definitions cover the HSR ALU registers, duplicate discard, node unicast, hashing, ageing, interrupt, and port map controls.
- PTP definitions cover clock control, RTC, rate adjustment, message configuration, trigger/timestamp units, GPIO control, event timestamp registers, and unit masks.
- Port definitions cover default/custom VID, port interrupts, MAC control, PHY basic/status/advertisement/MMD registers, SGMII register-window access, MIB counter registers, ACL access/action/ruleset registers, mirror/priority/authentication controls, policing/WRED, shaper credit increment, queue manager state, LUE controls, and PTP port delay/timestamp registers.
- Compatibility aliases such as `P_BCAST_STORM_CTRL`, `P_PRIO_CTRL`, `P_MIRROR_CTRL`, `P_PHY_CTRL`, `S_LINK_AGING_CTRL`, `S_MIRROR_CTRL`, and `S_FLUSH_TABLE_CTRL` map common KSZ names to KSZ9477 register names.

## Control Flow

This header has no executable control flow. It determines control flow indirectly by providing the constants that higher-level code writes and polls. Examples include VLAN operations polling `VLAN_START`, ALU operations polling `ALU_START` and `ALU_VALID`, static table operations polling `ALU_STAT_START`, MIB reads setting `MIB_COUNTER_READ`, ACL writes setting `PORT_ACL_WRITE`, and reset/setup paths toggling `SW_RESET`, `SW_JUMBO_PACKET`, `SW_MIB_COUNTER_FREEZE`, and related control bits.

The `PORT_CTRL_ADDR()` macro is central to per-port control flow because all port register accesses in the driver depend on the correct address mapping. Register suffixes such as `__1`, `__2`, and `__4` signal expected access width to the common regmap helpers and generated register tables.

## Dependencies

The file assumes kernel bitfield helpers and macros such as `BIT()` and `GENMASK()` are available through including translation units. It is consumed by `ksz9477.c`, `ksz9477_acl.c`, `ksz9477_tc_flower.c`, and likely common KSZ files that need chip-specific register offsets.

## Integration Points

- `ksz9477.c` uses the global, VLAN, ALU, MIB, PHY, SGMII, HSR, mirror, queue, MAC, and port membership definitions throughout setup and runtime operations.
- `ksz9477_acl.c` uses ACL and port MRI priority/authentication definitions to write ACL entries and enable/disable ACL processing.
- `ksz9477_tc_flower.c` includes this header for the same ACL-related constants indirectly needed by ACL helper calls.
- Common KSZ code can use the alias macros to share logic across chip families while targeting KSZ9477-specific offsets.

## Risks

- Register constants are hardware contracts. Any incorrect offset, bit mask, shift, or access width can cause silent hardware misconfiguration.
- `PORT_CTRL_ADDR()` depends on the KSZ9477 per-port bank layout. Reusing it for a chip with a different layout would target wrong registers.
- Some masks are raw numeric masks while others are `GENMASK()` values; callers must pair them with `FIELD_GET()` and `FIELD_PREP()` correctly.
- Alias macros may hide differences between chip families. Shared code must still honor chip metadata for port counts, capabilities, and unsupported blocks.
- This header contains definitions for features not fully implemented in the listed files, such as broader PTP, DLR, L3/L4 ACL, policing, and WRED; presence of a macro does not imply driver support.

## Test and Build Signals

- Build signals come from all users compiling successfully with these macros and no duplicate or missing definitions.
- Runtime validation requires hardware behavior: VLAN table reads/writes complete, ALU searches return sane entries, MIB counters read, ACL writes complete, PCS/PHY registers respond, and port setup affects expected link/forwarding behavior.
- Register-map regression tests should focus on width-sensitive registers with `__1`, `__2`, and `__4` suffixes and on per-port address calculation.
- Hardware bring-up logs and DSA functional tests are the main evidence that the register definitions are consistent with the silicon variant.
