# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/hw.h

## Purpose
`hw.h` declares the RTL8192DU USB hardware-control interface implemented by `hw.c`.

## Important APIs and Data Structures
The header declares hardware variable get/set, chip-version read, hardware init, card disable, interrupt enable/disable, network type setup, BSSID checking, beacon register setup, beacon interval update, interrupt mask update, and linked-state register handling. There are no local structs or constants.

## Control Flow
The header has no executable flow. It defines the functions used by USB software glue and other local modules to drive hardware initialization, runtime state changes, and shutdown.

## Dependencies
The prototypes require `struct ieee80211_hw`, `enum nl80211_iftype`, `bool`, and integer types to be visible from includers. Implementations depend on USB, rtlwifi, and shared RTL8192D helpers.

## Integration Points
`hw.c` includes this header for prototype consistency. Other RTL8192DU files include it when they need hardware operations, and the driver ops table can point to these functions.

## Risks
Any prototype mismatch can break the driver build or ops-table assignments. Since this header exposes lifecycle functions, stale declarations can hide serious bring-up or shutdown integration errors.

## Test and Build Signals
Successful compilation of `hw.c` and the RTL8192DU software glue is the main signal. Runtime signals are indirect through successful hardware init, network mode transitions, beacon programming, and card disable.
