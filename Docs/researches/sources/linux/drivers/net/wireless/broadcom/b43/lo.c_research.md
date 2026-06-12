# Research: sources/linux/drivers/net/wireless/broadcom/b43/lo.c

## Purpose
This file implements G-PHY local oscillator calibration and adjustment for B43. It measures feedthrough, searches LO I/Q control values, caches calibrated settings for attenuation combinations, maintains hardware power-control DC lookup tables, and periodically expires/recalibrates stale LO data.

## Important APIs and Data Structures
Important public functions are `b43_lo_g_adjust`, `b43_lo_g_adjust_to`, `b43_gphy_dc_lt_init`, `b43_lo_g_maintenance_work`, `b43_lo_g_cleanup`, and `b43_lo_g_init`. Internal structures include `struct lo_g_saved_values` for saving core/PHY/radio registers during calibration and `struct b43_lo_g_statemachine` for iterative I/Q probing.

Key helpers include `b43_find_lo_calib`, `b43_lo_write`, `lo_measure_feedthrough`, `lo_txctl_register_table`, `lo_measure_txctl_values`, `lo_read_power_vector`, `lo_measure_gain_values`, `lo_measure_setup`, `lo_measure_restore`, `lo_probe_possible_loctls`, `lo_probe_loctls_statemachine`, `b43_calibrate_lo_setting`, and `b43_get_calib_lo_settings`.

## Control Flow
Adjustment first normalizes RF attenuation for PAD mixer use, obtains an existing or newly calibrated LO setting for current attenuation, and writes the LO control pair to the PHY. Calibration suspends the MAC, saves many hardware registers, prepares the PHY/radio for measurement on channel 6, measures TX control/gain state as needed, searches neighboring I/Q values for lower feedthrough, restores saved hardware state, re-enables the MAC, and returns a cache entry.

Hardware power-control maintenance reads the firmware power vector and updates only affected DC lookup-table entries unless a full update is requested. Non-hardware-power-control maintenance expires old cached calibration entries and recalibrates the current setting when needed. Cleanup frees cached calibration list entries.

## Dependencies
The file depends on B43 core MMIO/SHM helpers, G-PHY structures and helpers from `phy_g.h`, radio/PHY register accessors, MAC suspend/enable helpers, timing helpers, jiffies, lists, and allocation APIs.

## Integration Points
G-PHY initialization and periodic work call into these APIs. `debugfs.c` reads the LO calibration state for reporting. The LO control structure lives under the G-PHY state in `struct b43_txpower_lo_control`, and the calibration depends on attenuation lists built elsewhere in the G-PHY code.

## Risks
Calibration directly manipulates many PHY and radio registers and relies on complete restore paths. It suspends the MAC around measurement, so failures or long measurement loops can affect traffic. Cache expiration uses jiffies-based timing. Hardware power-control DC table updates assume attenuation-list dimensions fit the 64 power-vector bits and 32-entry table. OOM during calibration leaves adjustment skipped.

## Test and Build Signals
Build requires `CONFIG_B43_PHY_G` because `lo.o` is selected with G-PHY support. Runtime signals include successful G-PHY init, valid LO debug output, no invalid I/Q warnings, stable TX power/radio behavior after calibration, periodic maintenance not leaking calibration entries, and DC lookup-table writes when hardware power control is active.
