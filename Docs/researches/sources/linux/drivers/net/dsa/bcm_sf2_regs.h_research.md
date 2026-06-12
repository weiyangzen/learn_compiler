# Research: sources/linux/drivers/net/dsa/bcm_sf2_regs.h

## Purpose
`bcm_sf2_regs.h` defines the register index enum, register offsets, bit fields, masks, and sizing constants used by the Broadcom SF2 core and CFP code. It is the hardware contract for switch control, internal PHY control, RGMII/LED configuration, interrupts, ACB queues, core port control, VLAN/FDB-related B53-accessed areas, CFP TCAM/action/meter/statistics registers, UDF programming, and egress queue counts.

## Important APIs and data structures
- `enum bcm_sf2_reg_offs` identifies entries in per-chip `reg_offsets` tables.
- Register groups include `REG_*` switch control indices, `INTRL2_*` interrupt registers, `ACB_*` congestion-control registers, `CORE_*` switch-core registers, and `CORE_CFP_*` classifier registers.
- Bit helpers include port IRQ masks, link/speed/duplex override fields, memory power-down fields, VLAN table fields, CFP operation selectors, action/policer fields, UDF slice fields, and queue constants.
- Sizing constants include `UDF_NUM_SLICES`, `UDFS_PER_SLICE`, `CFP_NUM_RULES`, and `SF2_NUM_EGRESS_QUEUES`.

## Control flow
The header has no executable control flow. It controls how callers in `bcm_sf2.c` and `bcm_sf2_cfp.c` encode hardware operations: resets are assembled from watchdog bits, link changes from override fields, interrupt enables from port-specific masks, ACB settings from queue offsets, and CFP operations from `CORE_CFP_ACC` operation and RAM-selection bits.

## Dependencies
This header depends on generic bit operations/macros supplied by included kernel headers in translation units. Its values are consumed by `bcm_sf2.h`, `bcm_sf2.c`, and `bcm_sf2_cfp.c`.

## Integration points
- Per-chip register offset tables in `bcm_sf2.c` index this header's `enum bcm_sf2_reg_offs`.
- MMIO helper functions in `bcm_sf2.h` read/write offsets defined here.
- CFP UDF layout code in `bcm_sf2_cfp.c` directly relies on UDF base offsets, data/mask port offsets, action/policer RAM fields, and TCAM access bits.
- B53 integration uses core page/register translation but still depends on core register offsets defined here for SF2-specific setup.

## Risks
- The visible macro `CHANGE_FWRD_MAP_OB_SHIT` appears misspelled and can cause integration mistakes if code expects `SHIFT`.
- The visible macro `TR_EETCMD_EETSEC_MASK` is not in this file, but the same typo pattern in the Hellcreek header shows why register headers need compile coverage.
- Field definitions encode hardware-specific layouts; wrong shifts or masks can silently program traffic forwarding, VLAN membership, or classifier behavior incorrectly.
- `P_TXQ_PSM_VDD(x)` shifts by port number and assumes the underlying register has enough field width for all ports used by the active switch.
- Static `CFP_NUM_RULES` is 256 while a BCM7278 compatible reports 128 runtime rules; users must not iterate past `priv->num_cfp_rules`.

## Test/build signals
Build validation is indirect through SF2 core and CFP compilation. Runtime signals include successful reset/link programming, correct interrupt acknowledgement, correct ACB queue threshold writes, functional VLAN/B53 operations, CFP rule insert/delete, and ethtool counter reads. Static checks should scan for unused or misspelled bit-field names and verify every enum index used by the driver has a valid offset for each OF data table.
