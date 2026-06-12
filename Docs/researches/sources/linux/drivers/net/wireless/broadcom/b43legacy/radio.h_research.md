# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/radio.h

## Purpose
This header exposes the b43legacy radio-control API and constants for default 2.4 GHz channel, TX antenna selection, and interference mitigation modes.

## Important APIs/Data Structures
It declares radio locking and 16-bit register access, 2050 radio initialization, radio power on/off, channel selection, A/BG TX power programming, default attenuation helpers, TX antenna selection, TSSI clearing, ACI detection/scanning, interference mitigation, NRSSI table access/update helpers, and calibration-value lookup. Constants include `B43legacy_RADIO_DEFAULT_CHANNEL_BG`, `B43legacy_RADIO_TXANTENNA_*`, and `B43legacy_RADIO_INTERFMODE_*`.

## Control Flow
Callers use this interface during device initialization, channel changes, power management, sysfs interference handling, RF-kill state changes, and PHY calibration. The header does not enforce locking, but the implementation provides `b43legacy_radio_lock` and `b43legacy_radio_unlock` for protected register sequences.

## Dependencies
It includes `b43legacy.h`, so users see the core device structures and register helpers. Implementation dependencies live in `radio.c` and PHY code.

## Integration Points
`phy.c`, `rfkill.c`, and `sysfs.c` are primary consumers. The constants must align with PHY interference mode state and the user-visible sysfs values exposed by `sysfs.c`.

## Risks
Interference and antenna constants duplicate semantically similar values in `phy.h`; mismatches could cause incorrect user-visible mode translation. Register-access declarations expose low-level hardware operations, so callers must obey driver lock and device-state assumptions.

## Test/Build Signals
Compile b43legacy with radio users. Runtime validation should confirm all declared routines link and that radio on/off, channel selection, and interference mode updates work through their callers.
