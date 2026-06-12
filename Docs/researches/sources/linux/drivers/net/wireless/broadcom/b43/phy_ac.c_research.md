# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_ac.c

## Purpose

`phy_ac.c` provides the minimal AC-PHY operation table used by the b43 common PHY layer. It allocates AC-specific private state, implements AC PHY/radio register access shortcuts for the 24-bit radio control/data window, selects default channels by band, and stubs TX power recalculation/adjustment as already complete.

## Important APIs/Data Structures

- `b43_phy_ac_op_allocate()` allocates `struct b43_phy_ac` with `kzalloc_obj()` and stores it in `dev->phy.ac`.
- `b43_phy_ac_op_free()` releases `dev->phy.ac` and clears the pointer.
- `b43_phy_ac_op_maskset()` writes the target register to `B43_MMIO_PHY_CONTROL`, then reads/modifies/writes `B43_MMIO_PHY_DATA`.
- `b43_phy_ac_op_radio_read()` and `b43_phy_ac_op_radio_write()` access AC radio registers through `B43_MMIO_RADIO24_CONTROL` and `B43_MMIO_RADIO24_DATA`.
- `b43_phy_ac_op_get_default_chan()` returns channel 11 on 2.4 GHz and channel 36 otherwise.
- `b43_phy_ac_op_recalc_txpower()` returns `B43_TXPWR_RES_DONE`.
- `b43_phy_ac_op_adjust_txpower()` is empty and safe only because recalc always reports done.
- `b43_phyops_ac` exports the AC `struct b43_phy_operations` table.

## Control Flow

AC PHY allocation is called by `b43_phy_allocate()` after `main.c` identifies `B43_PHYTYPE_AC`. Later common PHY wrappers call operation-table entries. The register path uses generic PHY read/write for full operations unless overridden; AC overrides `phy_maskset` and radio read/write. TX power periodic checks call `recalc_txpower()`, which immediately completes and does not schedule hardware adjustment.

The file does not implement AC-specific `prepare_structs`, `prepare_hardware`, `init`, `exit`, `software_rfkill`, `switch_analog`, or `switch_channel` callbacks. Those members are absent from `b43_phyops_ac` in this file.

## Dependencies

- Includes `b43.h` for device/MMIO helpers and allocation helpers.
- Includes `phy_ac.h` for `struct b43_phy_ac` and AC register constants.
- Depends on common PHY code in `phy_common.c` to select and dispatch `b43_phyops_ac`.
- Uses cfg80211 band state through `b43_current_band(dev->wl)` and `NL80211_BAND_2GHZ`.

## Integration Points

- Exported `b43_phyops_ac` is selected in `b43_phy_allocate()` when `CONFIG_B43_PHY_AC` and `B43_PHYTYPE_AC` are active.
- `main.c` has AC-specific firmware names for core revisions 40 and 42 and AC-specific core reset handling; this operation table is the PHY-side counterpart.
- The AC radio accessors integrate with common `b43_radio_read()`/`b43_radio_write()` wrappers.
- Default channel selection feeds `b43_phy_init()` and initial channel choice when mac80211 has not yet configured a chandef.

## Risks

- The operation table is incomplete relative to comments in `struct b43_phy_operations`; common init paths expect callbacks such as `switch_analog`, `init`, `software_rfkill`, and `switch_channel` to exist for a fully usable PHY. This file alone provides only a skeletal AC implementation.
- Empty TX power adjustment means AC TX power control is not implemented here.
- `b43_phy_ac_op_maskset()` performs read-modify-write without additional AC-specific synchronization beyond the common wrapper's MAC suspension expectations.
- Defaulting non-2.4 GHz to channel 36 assumes all other active bands are 5 GHz.

## Test/Build Signals

- Compile with `CONFIG_B43_PHY_AC` validates that `b43_phyops_ac` and `struct b43_phy_ac` are available.
- Runtime AC attach can reach allocation, but full start depends on the missing operation callbacks being supplied elsewhere or not being invoked; in this file they are not present.
- Useful failure signals include null callback crashes or warnings during `b43_phy_init()`, rfkill, channel switch, or core reset paths on AC hardware.
