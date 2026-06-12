# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/channel.h

## Purpose
This header declares the brcmsmac channel/regulatory manager interface and constants used for transmit-power/regulatory flag calculations.

## Important APIs/Data Structures
`BRCMS_TXPWR_DB_FACTOR` defines quarter-dBm conversion. Regulatory flag constants describe conducted/EIRP, DFS/TPC, no-OFDM, no-40MHz, no-MIMO, and EU radar variants. The API exposes channel manager attach/detach, chanspec validation, regulatory power-limit calculation, channel programming, and regulatory initialization.

## Control Flow
There is no executable flow. Callers use the declared lifecycle: attach the channel manager, initialize regulatory state, validate/program chanspecs, compute limits when changing channels, and detach on teardown.

## Dependencies
The declarations depend on brcmsmac core types such as `struct brcms_c_info`, `struct brcms_cm_info`, and `struct txpwr_limits`. It is implemented by `channel.c`.

## Integration Points
The header connects main driver setup, PHY/channel code, and cfg80211 regulatory initialization to the channel manager implementation.

## Risks
The power factor and flag constants are semantically tied to regulatory compliance and hardware power programming. Changing prototypes or constants requires auditing callers and hardware programming paths.

## Test/Build Signals
Build coverage comes from main/channel users. Runtime validation is visible through successful regulatory registration, legal channel changes, and expected TX power limits in hardware programming.
