# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_lp.c

## Purpose
`phy_lp.c` implements the b43 LP-PHY backend for IEEE 802.11a/g low-power PHY hardware. It handles SSB-only LP PHY allocation/init, SPROM power and RSSI extraction, rev-specific baseband and table initialization, radio 2062/2063 initialization and tuning, RC calibration, analog filter setup, TX power-control setup, gain override helpers, TX tone/sample generation, RX IQ calibration, periodic calibration, RF kill, antenna selection, channel switching, and the exported `b43_phyops_lp` operation table.

## Important APIs/data structures
The file exports `const struct b43_phy_operations b43_phyops_lp`. Key local structures include `struct b2062_freqdata`, `struct lpphy_stx_table_entry`, `struct lpphy_iq_est`, `struct lpphy_tx_gains`, `struct lpphy_rx_iq_comp`, and `struct b206x_channel`. It uses persistent `struct b43_phy_lp` state from `phy_lp.h`, including channel, antenna, SPROM-derived isolation/RSSI/power values, TX power-control mode, and calibration tracking. Important helpers include `lpphy_read_band_sprom()`, `lpphy_table_init()`, rev0/1 and rev2+ baseband init, `lpphy_2062_init()`, `lpphy_2063_init()`, `lpphy_radio_init()`, RC calibration routines, TX/RX gain override helpers, TX power-control mode read/write, `lpphy_tx_pctl_init()`, RX IQ calculation/calibration, and `lpphy_b2062_tune()`/`lpphy_b2063_tune()`.

## Control flow
Allocation creates `struct b43_phy_lp`; preparation clears it and sets the default antenna. Init rejects non-SSB buses, reads band-specific SPROM fields, initializes baseband tables and rev-specific baseband registers, initializes radio 2062 or 2063, runs RC calibration, switches to channel 7 as an init step, initializes TX power control, runs calibration, and leaves ACI init as TODO. Channel switching chooses the radio tuning routine based on radio version, performs PLL/VCO programming from channel tables, applies analog filter and gain-table updates for 2062, stores the new channel in LP state, and writes MMIO channel. Periodic 60-second work runs `lpphy_calibration()`, which suspends the MAC, saves/restores rev2+ digital filter state, disables TX power control, optionally runs PAPD calibration, restores TX power control, runs RX IQ calibration, and re-enables the MAC.

## Dependencies
The file includes `b43.h`, `main.h`, `phy_lp.h`, `phy_common.h`, `tables_lpphy.h`, Linux `cordic`, and allocation helpers. It depends on SSB bus/chipcommon/PMU APIs, SPROM fields, LP table helpers, radio register definitions from `phy_lp.h`, common b43 MMIO/PHY/radio/MAC helpers, and math helpers such as CORDIC and fixed-point division. LP support is explicitly constrained to `B43_BUS_SSB`.

## Integration points
`b43_phyops_lp` supplies allocation/free, prepare, init, PHY maskset, radio read/write, RF kill, analog switch, channel switch, default channel, RX antenna selection, TX-power callbacks, 15-second work, and 60-second calibration work. Channel switching integrates radio channel tables with common MMIO channel state. SPROM loading connects board data to baseband gain, RSSI, and TX power limits. The calibration routines integrate with MAC suspend/enable and common periodic work scheduling.

## Risks
The file is large, hardware-specific, and has many TODO markers: ACI init, 15-second work, TX power recalc/adjust, some calibration pieces, and comments questioning placement or behavior. It has separate rev0/1 versus rev2+ paths and separate 2062 versus 2063 radio paths; regressions can be isolated to one hardware generation. Channel tuning performs fixed-point PLL math and VCO calibration, returning errors if channel table data is missing or calibration fails. Several helpers temporarily override gains, CRS/deaf state, and TX power control, so missing restore steps can leave hardware in a bad state.

## Test/build signals
Build signals include successful resolution of LP table helpers, SSB PMU APIs, CORDIC support, and radio register definitions. Runtime signals include no `LP-PHY is supported only on SSB` error on supported hardware, successful channel-7 init switch, no tune errors from 2062/2063 paths, stable MAC suspend/enable around calibration, and successful association after RF kill and channel changes. Current TX power recalc/adjust callbacks are TODO/no-op and should be treated as an expected limitation.
