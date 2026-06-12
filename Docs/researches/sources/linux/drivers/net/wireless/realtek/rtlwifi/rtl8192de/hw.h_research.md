# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/hw.h

## Purpose
This header declares PCI RTL8192DE hardware operation functions.

## Important APIs/Data Structures
It declares register get/set, interrupt recognition/control, hardware init/disable, network type and BSSID configuration, beacon register setup, interrupt mask update, DBI dword read/write, suspend/resume, and linked-channel IQK handling.

## Control Flow
The header has no executable control flow. It defines the callable surface implemented by `hw.c`.

## Dependencies
It requires rtlwifi/mac80211 types such as `struct ieee80211_hw`, `struct rtl_int`, and `enum nl80211_iftype`.

## Integration Points
PCI-specific driver setup outside the listed files likely stores these functions in the hardware operations table. `hw.c` includes it for internal consistency, and other RTL8192DE files can call these operations directly.

## Risks
The functions include low-level lifecycle operations; mismatched prototypes would break init, interrupt, suspend, or media-state integration. Loosely typed `u8 *val` register APIs require careful caller discipline.

## Test/Build Signals
Successful module compilation validates prototypes. Runtime validation occurs through all major device lifecycle paths: init, link, interrupt handling, beacon setup, suspend/resume, and card disable.
