# Research: sources/linux/drivers/net/wireless/ath/debug.c

## Purpose
`debug.c` provides a small shared ath debug utility for converting nl80211 interface types to human-readable strings.

## Important APIs and Data Structures
The exported API is `ath_opmode_to_string(enum nl80211_iftype opmode)`. It returns string literals for common modes including unspecified, adhoc, station, AP, AP-VLAN, WDS, monitor, mesh, P2P client/GO, OCB, and a default `UNKNOWN`.

## Control Flow
Control flow is a single `switch` over `enum nl80211_iftype`, returning immediately for each known case.

## Dependencies
The file includes `ath.h` and Linux export support. It depends on nl80211 interface-type enumerators provided through ath/mac80211 headers.

## Integration Points
Other ath-family drivers can call the exported symbol for log messages, debugfs output, or diagnostics where interface mode names are useful.

## Risks
The mapping can become stale when nl80211 adds new interface types. Unknown values are handled safely but lose specificity.

## Test and Build Signals
Build signal is successful export of `ath_opmode_to_string`. Test signals are simple unit-style checks or log paths confirming known enum values produce expected stable strings and unknown values produce `UNKNOWN`.
