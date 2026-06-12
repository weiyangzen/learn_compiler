# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/phy.c

## Purpose
This file implements the b43legacy PHY programming layer for old Broadcom 43xx devices. It initializes A/B/G PHY revisions, programs AGC and tables, manages antenna diversity, local oscillator calibration, TSSI-to-dBm conversion, transmit power tracking, baseband attenuation, and power-saving control bits.

## Important APIs/Data Structures
Public entry points include `b43legacy_phy_lock`, `b43legacy_phy_unlock`, `b43legacy_phy_read`, `b43legacy_phy_write`, `b43legacy_phy_init_tssi2dbm_table`, `b43legacy_phy_init`, `b43legacy_phy_calibrate`, `b43legacy_phy_lo_b_measure`, `b43legacy_phy_lo_g_measure`, `b43legacy_phy_lo_adjust`, `b43legacy_phy_xmitpower`, `b43legacy_phy_set_antenna_diversity`, `b43legacy_phy_set_baseband_attenuation`, and `b43legacy_power_saving_ctl_bits`. The code operates primarily on `struct b43legacy_wldev`, `struct b43legacy_phy`, `struct b43legacy_lopair`, and board/SPROM calibration values.

## Control Flow
Initialization dispatches by PHY type and revision. B/G setup programs register defaults, AGC, OFDM/G tables, radio interaction state, loopback gain, LO pairs, TSSI tables, and antenna settings. LO calibration saves temporary radio/PHY state, searches correction pairs, writes the best values, then restores state. Transmit-power control estimates output power from TSSI, clamps baseband/radio attenuation and TX control values into supported ranges, and writes new radio/PHY settings.

## Dependencies
The file depends on low-level MMIO helpers from `b43legacy.h`, radio access from `radio.c`, interference/noise helpers from `ilt.c`, firmware/board fields in `main.h`, mac80211-visible configuration state, SPROM calibration data, kernel delays, and b43legacy register constants from `phy.h`.

## Integration Points
Main device bring-up calls PHY initialization after the core and firmware are ready. Radio code calls NRSSI and calibration helpers. Sysfs interference changes and channel/radio configuration paths rely on PHY fields updated here. TX/RX paths consume PHY-calibrated RSSI, antenna, and power state.

## Risks
Most logic is hardware-revision-specific and register-order-sensitive. Calibration paths temporarily overwrite many PHY/radio registers, so missing restores can leave devices unusable. TSSI table generation depends on SPROM coefficients and can fail or produce invalid power estimates. Several loops and magic constants encode old reverse-engineered hardware behavior, making small changes risky without device testing.

## Test/Build Signals
Build coverage requires `CONFIG_B43LEGACY`. Runtime signals are successful probe on A/B/G legacy devices, stable channel changes, usable RSSI, successful TX power adjustment, LO calibration without warnings, antenna diversity behavior, and no regressions in suspend/resume or hardware-radio toggling.
