# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_a.h

## Purpose

`phy_a.h` defines OFDM/A-PHY register addresses, bit masks, OFDM table identifiers, and table access function prototypes. It is a register contract header for A-PHY and OFDM portions of related PHY implementations rather than a complete PHY implementation.

## Important APIs/Data Structures

- Register routing is based on `B43_PHY_OFDM()` from `phy_common.h`; all `B43_PHY_*` OFDM register constants include the OFDM routing bits.
- Important register constants include versioning, baseband configuration, powerdown, LNA/HPF and LPF gain controls, carrier sense threshold registers, antenna diversity registers, I/Q balance, TSSI controls, ADC/temp sense, clip thresholds, gain lookup table bases, and OFDM table control/data registers.
- Antenna-related masks include `B43_PHY_BBANDCFG_RXANT`, `B43_PHY_ANTDWELL_AUTODIV1`, and `B43_PHY_ANTWRSETT_ARXDIV`.
- OFDM table access is encoded with `B43_OFDMTAB(number, offset)`, `B43_PHY_OTABLENR_SHIFT`, `B43_PHY_OTABLEOFF`, and `B43_PHY_OTABLENR`.
- Named table IDs include AGC, gain, WRSSI, noise scale, rotor, DAC, DC, TSSI, DCBIAS, and several unknown/TODO names preserved from hardware reverse engineering.
- Prototypes: `b43_ofdmtab_read16()`, `b43_ofdmtab_write16()`, `b43_ofdmtab_read32()`, and `b43_ofdmtab_write32()`.

## Control Flow

This header does not execute logic. Consumers use its constants to select PHY registers or OFDM table rows, then call the table accessors or generic PHY read/write helpers. The `B43_OFDMTAB()` macro combines table number and offset into the encoded selector expected by OFDM table access routines.

## Dependencies

- Includes `phy_common.h` for PHY routing macros and `struct b43_wldev`.
- Depends on b43 PHY register access implementations elsewhere for actual MMIO behavior.
- The table accessor prototypes require a `struct b43_wldev *` and fixed-width integer types.

## Integration Points

- Used by A/G/OFDM PHY code to program analog/baseband, AGC/gain, antenna diversity, TSSI, and calibration tables.
- The register constants integrate with the common `b43_phy_read()`, `b43_phy_write()`, `b43_phy_mask()`, and `b43_phy_maskset()` helpers.
- OFDM table accessors are the explicit API for table-oriented PHY state instead of direct ad hoc control/data register writes by callers.

## Risks

- Several constants are marked `FIXME`, `TODO rename`, or `TODO remove`, which indicates partial hardware knowledge and risk when modifying names or semantics.
- Register routing bits are embedded into constants; using raw offsets where routed constants are expected, or vice versa, can access the wrong register space.
- Table IDs can alias by design, such as AGC/gain variants sharing encoded numbers with different offsets; callers need to know the target PHY revision context.
- No type safety separates register constants from table selectors.

## Test/Build Signals

- Build failures in consumers catch renamed or removed constants and accessor prototype drift.
- Runtime validation is indirect through PHY initialization, calibration, antenna behavior, and TX power stability on A/OFDM-capable hardware.
- Debug builds can help catch invalid PHY access sequencing through common PHY register access warnings.
