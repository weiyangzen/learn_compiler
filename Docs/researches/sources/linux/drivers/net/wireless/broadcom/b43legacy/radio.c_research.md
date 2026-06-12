# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/radio.c

## Purpose
This file implements b43legacy radio-register access and RF calibration/control. It handles radio locking, 2050 radio initialization, channel selection, TX antenna/power programming, NRSSI calibration, adjacent-channel-interference detection, interference mitigation modes, radio on/off, and TSSI cleanup.

## Important APIs/Data Structures
Public functions include `b43legacy_radio_lock`, `b43legacy_radio_unlock`, `b43legacy_radio_read16`, `b43legacy_radio_write16`, `b43legacy_radio_init2050`, `b43legacy_radio_selectchannel`, `b43legacy_radio_set_txantenna`, `b43legacy_radio_set_txpower_a`, `b43legacy_radio_set_txpower_bg`, `b43legacy_default_baseband_attenuation`, `b43legacy_default_radio_attenuation`, `b43legacy_default_txctl1`, `b43legacy_radio_aci_detect`, `b43legacy_radio_aci_scan`, `b43legacy_radio_set_interference_mitigation`, NRSSI helpers, `b43legacy_radio_turn_on`, `b43legacy_radio_turn_off`, and `b43legacy_radio_clear_tssi`.

## Control Flow
Radio access locks the hardware, selects the register offset, and reads or writes MMIO data registers. Initialization programs revision-specific 2050 values, applies boardflag and PHY-type conditions, initializes NRSSI state, and selects the default channel. Channel selection validates B/G channels, writes PLL/synthesizer values, optionally runs a synthesizer power-up workaround, and records the current channel. Interference mitigation saves register stacks, applies non-WLAN or WLAN mitigation register sequences, and restores them on disable. TX power helpers convert requested power into baseband, PA, DAC, and radio attenuation register values.

## Dependencies
The file depends on `phy.h` register definitions and helpers, b43legacy MMIO/host-flag access, `ilt` table access, SPROM boardflags, delays, assertions, and current PHY/radio revision fields in `struct b43legacy_phy`.

## Integration Points
PHY initialization and calibration call radio routines extensively. Sysfs interference control delegates to `b43legacy_radio_set_interference_mitigation`. RF-kill polling turns the radio on or off through this file. Channel changes and TX power management use the exported radio API.

## Risks
Many register sequences are revision-specific and include stack-save/restore macros; mismatched restore order can corrupt RF state. Interference mitigation is only meaningful for certain G-PHY/radio combinations. Channel and power changes interact with PHY calibration, so callers must hold appropriate driver locks. Hardware-off handling must respect forced shutdown and physical switch state.

## Test/Build Signals
Build with b43legacy radio users. Runtime checks should cover initial radio bring-up, channel changes across 2.4 GHz channels, RF-kill toggles, TX power changes, ACI scan, interference mode sysfs changes, NRSSI calibration, and suspend/resume restoration.
