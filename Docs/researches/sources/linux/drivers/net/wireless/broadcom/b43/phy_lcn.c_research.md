# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_lcn.c

## Purpose
`phy_lcn.c` implements the b43 LCN-PHY backend for 802.11n low-cost PHY hardware. It handles radio 2064 initialization and channel tuning, LCN baseband setup, table loading, transmit filter selection, fixed/manual TX gain setup, spur avoidance through chipcommon PLL programming, RF kill, analog switching, channel switching, and the exported `b43_phyops_lcn` operation table.

## Important APIs/data structures
The file exports `const struct b43_phy_operations b43_phyops_lcn`. Local data structures are `struct lcn_tx_gains`, `struct lcn_tx_iir_filter`, and `enum lcn_sense_type`. Persistent state comes from `struct b43_phy_lcn` in `phy_lcn.h`, including hardware power-control capability/current index fields. Important helpers include `b43_radio_2064_channel_setup()`, `b43_radio_2064_init()`, AFE toggling, PA/DAC/baseband multiplier helpers, TX power offset clearing, rev0 baseband init, board-unit tweaks, temperature/VBAT sense setup, CCK/OFDM IIR filter loaders, TX gain override/programming, TX power-control initialization, spur avoidance, and `b43_phy_lcn_set_channel()`.

## Control flow
Allocation creates and attaches `struct b43_phy_lcn`; preparation clears it. Init performs early PHY register setup, toggles AFE power-down, initializes LCN tables, runs rev0 baseband setup and board-unit tweaks, initializes radio 2064, initializes TX power control on 2 GHz, switches to the current channel, programs chipcommon regulator/chip controls, and performs final PHY toggles. Channel switching validates 2 GHz channels 1-14, applies channel-specific PLL/spur tweaks, runs radio 2064 channel setup, toggles AFE, writes SFO configuration values, selects channel-14-specific CCK filters or normal filters, loads OFDM filters, and updates a PHY control field. RF kill masks/sets LCN RF control registers to power blocks down or clears the overrides when unblocked.

## Dependencies
The file includes `b43.h`, `phy_lcn.h`, `tables_phy_lcn.h`, and `main.h`, plus Linux allocation helpers. It depends on LCN table helpers (`b43_lcntab_write()` and table initialization), BCMA chipcommon/PMU PLL APIs, cfg80211 channel state, common b43 PHY/radio/MMIO/MAC helpers, and register definitions from `phy_lcn.h`. The implementation assumes radio version 0x2064 for its full radio init path.

## Integration points
`b43_phyops_lcn` connects allocation/free, init, PHY maskset, radio access, software RF kill, analog switch, channel switch, default channel, and TX-power callbacks to the common b43 core. `b43_phy_lcn_set_channel()` integrates current mac80211 channel state with table/filter programming and BCMA PLL updates. TX gain and table routines bridge LCN hardware setup with common b43 power-control lifecycle, although adaptive recalc/adjust callbacks are currently no-ops.

## Risks
The file has multiple TODO/FIXME markers around radio channel setup, hardware power control support, and incomplete calibration paths. `hw_pwr_ctl_capable` currently leads to an error message rather than full support, while the non-capable path programs fixed gains. Channel support rejects non-2 GHz operation despite some 5 GHz branches in gain setup. Filter selection uses hard-coded values with comments comparing wl and brcmsmac behavior. Indexing `sfo_cfg[channel->hw_value - 1]` depends on prior channel validation.

## Test/build signals
Build signals include successful resolution of LCN table helpers, BCMA chipcommon APIs, and register macros. Runtime signals include no warning for unsupported radio versions on 2064 hardware, successful channel switch on channels 1-14, no invalid SFO index, visible PLL/spur mode changes for affected channels, association after init, and expected no-op behavior from TX power recalc/adjust callbacks. Error logs about unsupported hardware TX power control identify an incomplete path rather than a compile issue.
