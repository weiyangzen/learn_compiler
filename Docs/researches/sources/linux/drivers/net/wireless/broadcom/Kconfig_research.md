# Research: sources/linux/drivers/net/wireless/broadcom/Kconfig

## Purpose
This Kconfig file defines the Broadcom wireless vendor menu gate and includes the Kconfig files for the Broadcom wireless driver families below it.

## Important APIs and Data Structures
The only symbol defined here is `WLAN_VENDOR_BROADCOM`, a boolean menu selector defaulting to `y`. The file sources the B43, B43 legacy, and brcm80211 Kconfig trees when the vendor selector is enabled.

## Control Flow
Kconfig evaluation first presents `WLAN_VENDOR_BROADCOM`. If selected, the `if WLAN_VENDOR_BROADCOM` block exposes the subordinate driver configuration files. If it is disabled, the specific Broadcom driver prompts are skipped without directly changing kernel behavior.

## Dependencies
This file depends on the broader kernel Kconfig system and the three sourced relative Kconfig paths. It does not declare hardware, bus, or driver dependencies itself.

## Integration Points
The vendor symbol is consumed by the wireless driver configuration hierarchy and indirectly controls whether users can configure `b43`, `b43legacy`, and `brcm80211` options from this menu.

## Risks
The file is intentionally small; the main risk is source-path drift if subordinate directories move or are renamed. Disabling the vendor gate can hide needed driver options from configuration tooling.

## Test and Build Signals
Configuration tests should show a "Broadcom devices" menu under wireless vendors and reveal the three sourced driver families when enabled. Build impact is indirect through the subordinate symbols selected by those files.
