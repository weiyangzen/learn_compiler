# Research: sources/linux/drivers/net/dsa/microchip/ksz8_reg.h

## Purpose
This header defines KSZ8-family register offsets, bit masks, table identifiers, counter constants, PHY-emulation constants, and feature-specific control bits used by `ksz8.c` and common KSZ chip data.

## Important APIs/Data Structures
- Switch-global control registers cover reset, aging, VLAN enablement, mirroring, flow control, power management, PME, interrupts, and tail tagging.
- Per-port register macros cover broadcast storm control, priority, tag insertion/removal, mirror state, VLAN membership, ingress filtering, flow control, STP/auth state, link status, local/remote advertisement, and cable diagnostics.
- Table constants cover indirect access to static MAC, VLAN, dynamic MAC, MIB, EEE, ACL, and PME regions.
- Chip IDs such as `KSZ8795_ID_HI`, `KSZ8795_ID_LO`, and `KSZ8863_ID_LO` support PHY ID emulation.
- KSZ8463-specific registers cover reset, fiber/copper mode, PTP disablement, and DSP adjustment.
- MIB constants and table-size constants define counter extraction and dynamic MAC table scanning.

## Control Flow
This file has no runtime control flow. Its constants are consumed by KSZ8 code paths that program hardware, decode PHY-like registers, and access indirect tables.

## Dependencies
It relies on standard bit macros such as `BIT()` and `GENMASK()` being available through including source context. The definitions are paired with family-specific arrays in the common KSZ data model.

## Integration Points
`ksz8.c` uses these macros for nearly every KSZ8 operation. `ksz8863_smi.c` indirectly depends on them through `ksz8.h` and common chip registration. The common Microchip Makefile builds `ksz8.c` into the shared `ksz_switch` object where these definitions are applied.

## Risks
The header intentionally mixes common KSZ8 definitions with variant-specific definitions, so using a register on the wrong chip family can corrupt unrelated state. Some masks are interpreted through chip-specific shift/mask arrays, so macro and chip-data consistency is critical. Table and counter constants define hardware limits that upper layers must respect.

## Test/Build Signals
Compilation of `ksz8.c` validates symbol availability. Runtime signals include correct reset behavior per family, valid PHY ID emulation, working VLAN/static/dynamic MAC table access, accurate MIB counters, correct tail tagging, and KSZ8463-specific PTP/fiber setup behaving as expected.
