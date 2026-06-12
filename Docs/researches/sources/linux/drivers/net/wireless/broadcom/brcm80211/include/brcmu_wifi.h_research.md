# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/include/brcmu_wifi.h

## Purpose
This header defines shared Broadcom Wi-Fi constants for channels, chanspecs, bands, bandwidth capabilities, rates, MCS bitmap length, security algorithms, WPA/WPA2/WPA3 auth flags, frame length constants, and HT STBC values.

## Important APIs/Data Structures
Important channel macros include `CHSPEC_CHANNEL`, `CHSPEC_BAND`, `CHSPEC_BW`, `CHSPEC_IS*`, `CHSPEC_SB_*`, `CHSPEC_CTL_CHAN`, and `CHSPEC2BAND`. Inline helpers calculate lower/upper 20 MHz sidebands, band unit, 20 MHz chanspec construction, and next 20 MHz channel.

Rate constants are in 500 kbps units from `BRCM_RATE_1M` through `BRCM_RATE_54M`, with `BRCM_MAXRATE` and `MCSSET_LEN`. Security constants cover WEP/TKIP/AES enable bits and WPA/WPA2/WPA3 authentication modes.

## Control Flow
The header's inline control flow derives control-channel numbers from sideband bits, chooses 2G/5G band units from a chanspec, constructs a 20 MHz chanspec based on channel number, and advances channel numbers by 20 MHz spacing when possible.

## Dependencies
It includes Linux Ethernet address definitions and IEEE 802.11 definitions for shared WLAN constants. Several macros reference `BRCM_BAND_*` values from `defs.h`, so includers that use those macros must include compatible definitions.

## Integration Points
Broadcom channel code, rate code, security configuration, and PHY/STF logic use these constants. `rate.c` consumes rate and MCS definitions, `d11.c` consumes channel spacing/band constants, and brcmsmac public headers embed these values in ratesets and BSS information.

## Risks
Chanspec macros assume Broadcom's 16-bit layout and fixed 2G/5G channel thresholds. `CHSPEC_CTL_CHAN` chooses lower or upper sideband based on the lower-sideband test and treats all other cases as upper, so callers should ensure the chanspec is 40 MHz with a meaningful sideband. Security/auth bit values are user-visible driver contracts.

## Test/Build Signals
Compile users of channel and rate macros. Tests should cover 2G/5G 20 MHz chanspec construction, lower/upper sideband control-channel calculations, band unit selection, next-channel bounds, rate constants matching 500 kbps units, and security bitmask propagation.
