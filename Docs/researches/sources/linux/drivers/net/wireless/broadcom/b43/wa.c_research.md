# Research: sources/linux/drivers/net/wireless/broadcom/b43/wa.c

## Purpose

`wa.c` implements PHY workarounds for legacy b43 G PHY devices. It initializes gain-related registers and applies a sequence of table/register fixes for RSSI, analog behavior, fine frequency, noise figure, rotor, noise scale, retard, min-sigma-square, carrier sense, AGC, board-specific gain, and CPLL non-pilot behavior.

## Important APIs/Data Structures

- Public entry points are `b43_wa_initgains` and `b43_wa_all`.
- Static helper routines each apply one workaround family, for example `b43_wa_rssi_lt`, `b43_wa_fft`, `b43_wa_nft`, `b43_wa_nst`, `b43_wa_altagc`, and `b43_wa_boards_g`.
- The code uses table arrays from `tables.h`, including fine frequency, noise, rotor, noise scale, retard, and sigma-square data.
- Device state is read through `struct b43_wldev`, `struct b43_phy`, SPROM board flags, board vendor/type/revision, and PHY revision/type fields.

## Control Flow

`b43_wa_initgains` writes a fixed gain initialization sequence and branches on PHY revision for OFDM table and register differences. `b43_wa_all` is the main dispatcher: it only supports `B43_PHYTYPE_G`, chooses a workaround sequence by G PHY revision, applies board-specific G workarounds, warns for unsupported PHY types/revisions, and always finishes with `b43_wa_cpll_nonpilot`.

For G PHY rev1, the dispatcher applies CRS, CCK shift, FFT, noise, rotor, noise scale, retard, WRSSI offset, and alternate AGC setup. For rev2 and rev6-9, it additionally applies original TR lookup values, RSSI lookup, min sigma square, analog configuration, and TX-power-off/RX-power-on timing. Helper routines then write PHY registers, OFDM tables, generic tables, or radio registers as needed.

## Dependencies

- Includes `b43.h`, `main.h`, `tables.h`, `phy_common.h`, and `wa.h`.
- Uses register helpers `b43_phy_write`, `b43_phy_read`, `b43_phy_mask`, `b43_phy_set`, `b43_phy_maskset`, `b43_radio_write16`, `b43_radio_set`, `b43_ofdmtab_write16`, `b43_ofdmtab_write32`, and `b43_gtab_write`.
- Depends on G PHY/OFDM table constants, board constants such as `SSB_BOARDVENDOR_BCM` and `SSB_BOARD_BU4306`, and SPROM flags such as `B43_BFL_EXTLNA` and `B43_BFL_FEM`.

## Integration Points

This file provides the workaround layer called during legacy PHY bring-up. It integrates with the common b43 PHY register API, OFDM/generic table writers, and static table payloads from `tables.h`. Board-specific handling ties SPROM and SSB board identity to PHY table adjustments for G devices with external LNA or FEM configurations.

## Risks

- Unsupported PHY revisions/types only trigger `B43_WARN_ON`, so callers must avoid invoking this path for non-G PHYs unless warning behavior is acceptable.
- Many register constants and magic values are hardware-specific and revision-sensitive; small changes can alter RF behavior.
- Some code paths are marked incomplete or review-worthy, such as the disabled APHY rev2 RSSI alternate path and the `case 1://XXX review rev1` marker.
- Workaround order matters because later helpers can depend on earlier table/register state.

## Test/Build Signals

- Build signals verify all table arrays and register constants from `tables.h`/PHY headers are available.
- Runtime signals are mainly `B43_WARN_ON` for unsupported PHY type/revision and implicit hardware behavior after writes.
- Functional validation requires G PHY devices across rev1, rev2, and rev6-9 plus representative board flag combinations; normal unit tests cannot validate RF-side effects.
