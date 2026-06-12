# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/ilt.c

## Purpose
`ilt.c` provides initial internal lookup table data for legacy Broadcom PHY calibration and helper functions to read/write the device ILT registers.

## Important APIs and Data Structures
- Constant tables include rotor, retard, fine frequency A/G, noise tables for A/G variants, noise-scale tables, and sigma-square tables.
- Table sizes are declared in `ilt.h` and enforced by array declarations.
- `b43legacy_ilt_write()` writes a 16-bit value to an ILT offset.
- `b43legacy_ilt_write32()` writes a 32-bit value through the paired high/low ILT data registers.
- `b43legacy_ilt_read()` reads a 16-bit value from an ILT offset.

## Control Flow
The data tables are passive constants used by PHY initialization/calibration code. The access helpers first write the target offset to `B43legacy_PHY_ILT_G_CTRL`, then access `B43legacy_PHY_ILT_G_DATA1` and, for 32-bit writes, `B43legacy_PHY_ILT_G_DATA2`.

## Dependencies
This file depends on `b43legacy.h`, `ilt.h`, and `phy.h`. Hardware access flows through `b43legacy_phy_write()` and `b43legacy_phy_read()` from the PHY layer.

## Integration Points
PHY initialization and calibration routines consume the exported tables and ILT access helpers to program hardware lookup tables. The symbols declared in `ilt.h` are built unconditionally through the b43legacy Makefile.

## Risks
Lookup table contents are hardware-tuning data; accidental numeric changes can degrade radio calibration, noise estimation, or frequency behavior. The 32-bit write order is hardware-specific. The helpers assume callers provide valid offsets and appropriate PHY locking/context.

## Test/Build Signals
Build signals are successful linkage of all table symbols referenced from PHY code. Runtime signals are successful PHY initialization, stable calibration, reasonable noise/TX power behavior, and no PHY register access warnings.
