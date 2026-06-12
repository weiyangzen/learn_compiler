# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_ht.h

## Purpose
`phy_ht.h` defines the public HT-PHY register map, channel table PHY payload, persistent HT state, and operation-table declaration for the b43 HT-PHY implementation.

## Important APIs/data structures
The header defines many HT register constants for baseband config, band control, table address/data access, classifier control, sample playback, RSSI, TSSI, bandwidth registers, TX power-control registers, RF sequence registers, RF control, AFE control, and B-mode support registers. `struct b43_phy_ht_channeltab_e_phy` carries six bandwidth register values used during channel setup. `struct b43_phy_ht` stores three-core RF control save slots, TX power-control enable state, per-core power indexes, saved baseband multipliers, and idle TSSI values. It declares `extern const struct b43_phy_operations b43_phyops_ht`.

## Control flow
The header has no runtime flow. `phy_ht.c` reads the register constants during init, channel setup, sample/RSSI/TSSI work, and RF kill handling. The common core enters HT behavior through the exported `b43_phyops_ht` table.

## Dependencies
The header includes `phy_common.h` for shared PHY address macros and common types. It relies on b43/common definitions for `struct b43_phy_operations` and the device context types used by operation callbacks. Some macros use address-space wrappers such as `B43_PHY_OFDM()`, `B43_PHY_EXTG()`, and `B43_PHY_N_BMODE()`.

## Integration points
`phy_ht.c` consumes this header directly. Channel table providers in `tables_phy_ht.h` embed `struct b43_phy_ht_channeltab_e_phy` or compatible data. The common b43 PHY dispatcher references `b43_phyops_ht` to route device operations for HT PHY hardware.

## Risks
The register constants are direct hardware ABI. Confusing plain addresses with wrapped OFDM/EXTG/N-BMODE addresses would cause writes to the wrong PHY space. `struct b43_phy_ht` assumes three cores for several arrays; any future hardware with a different core count would need coordinated changes. Several TX power and RSSI fields are stateful across calibration, so preparation must initialize them consistently with `phy_ht.c`.

## Test/build signals
Compile signals include successful use of all register macros and struct fields by `phy_ht.c` and table code. Runtime signals are indirect: HT init should correctly write bandwidth registers from `struct b43_phy_ht_channeltab_e_phy`, save/restore three RF control values, and update per-core idle TSSI/power indexes without out-of-bounds access.
