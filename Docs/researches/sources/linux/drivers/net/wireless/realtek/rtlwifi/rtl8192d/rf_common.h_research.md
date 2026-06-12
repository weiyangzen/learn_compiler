# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/rf_common.h

## Purpose
This header declares RTL8192D RF6052 common radio programming helpers.

## Important APIs/Data Structures
It exposes functions for RF bandwidth selection, CCK TX power programming, and OFDM TX power programming. The CCK/OFDM setters accept per-path power-level arrays and, for OFDM, the channel number.

## Control Flow
The header is declarative. Control flow is implemented in `rf_common.c`.

## Dependencies
It depends on `struct ieee80211_hw` and fixed-width integer types from the surrounding kernel/rtlwifi headers.

## Integration Points
`phy_common.c` includes this header and delegates TX power and bandwidth hardware writes to these functions. PCI PHY setup code also relies on the exported routines through common PHY flows.

## Risks
The API accepts raw `u8 *` arrays and assumes at least path A/B entries. Incorrect array lifetime or indexing by callers can corrupt TX power decisions.

## Test/Build Signals
Successful RTL8192D/RTL8192DE compilation validates declarations. Runtime signals are correct bandwidth and TX power programming after channel changes and init.
