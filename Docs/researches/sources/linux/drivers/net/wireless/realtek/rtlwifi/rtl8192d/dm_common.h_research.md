# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/dm_common.h

## Purpose
This header declares RTL8192D common dynamic-management APIs and constants for DIG, thermal power tracking, EDCA turbo, rate adaptation, and dynamic high-power limits.

## Important APIs/Data Structures
It defines DIG disable bits, OFDM/CCK swing table sizes, false-alarm thresholds, RX path thresholds, RATR states, CCK/CTS thresholds, dynamic high-power levels, driver-versus-firmware DM modes, and near-field TX power thresholds. Enumerations cover CCA path state, RF save/normal state, and software antenna switch values. The exported prototypes map to the implementation in `dm_common.c`.

## Control Flow
There is no executable control flow beyond declarations. Consumers initialize DM state, run periodic watchdog routines, collect false-alarm counts, update DIG, and adjust EDCA/rate-adaptation through the declared functions.

## Dependencies
The header expects Linux bit macros and rtlwifi core types such as `struct ieee80211_hw`. It is included by RTL8192D common implementation files and PCI-specific RTL8192DE dynamic-management code.

## Integration Points
`rtl8192de/dm.c` uses these constants and functions to set up and run the PCI watchdog path. `hw_common.c` calls EDCA and rate-table helpers, and `phy_common.c` can call `rtl92d_dm_write_dig` while pausing/resuming DM during scans.

## Risks
The constants are hardware-tuned thresholds; changing them can alter RF sensitivity, throughput, power, or interoperability. The header name guard uses RTL92D naming while PCI headers may still carry RTL92C-era guard names elsewhere, so include consistency matters during refactors.

## Test/Build Signals
Successful compilation of RTL8192D/RTL8192DE users validates prototypes and constants. Runtime validation comes from stable DIG, EDCA, and TX power tracking behavior under the watchdog.
