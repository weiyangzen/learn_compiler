# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/rtl8180/rtl8225se.h

## Purpose
This header exposes the RTL8225-SE radio interface used by the RTL8187SE path of the rtl8180 driver. It centralizes analog power constants, power-state naming, PHY write wrappers, and RF operation prototypes.

## Important APIs/Data Structures
Important constants are `RTL8225SE_ANAPARAM_ON`, `RTL8225SE_ANAPARAM2_ON`, `RTL8225SE_ANAPARAM_OFF`, `RTL8225SE_ANAPARAM_OFF2`, `RTL8225SE_ANAPARAM2_OFF`, and `RTL8225SE_ANAPARAM3`. `enum rtl8187se_power_state` names on, off, and sleep states. Inline helpers `rtl8225se_write_phy_ofdm()` and `rtl8225se_write_phy_cck()` call `rtl8180_write_phy()`, with the CCK helper setting the high selector bit. The public declarations are `rtl8187se_detect_rf()`, `rtl8225se_rf_stop()`, `rtl8225se_rf_set_channel()`, `rtl8225se_rf_conf_erp()`, and `rtl8225se_rf_init()`.

## Control Flow
The header has no runtime control flow beyond the two inline wrappers. OFDM writes pass the address and data directly to the base PHY writer. CCK writes OR `0x10000` into the data word so the common PHY write path selects the CCK bank.

## Dependencies
The header assumes `struct ieee80211_hw`, `struct ieee80211_conf`, `struct ieee80211_bss_conf`, and `struct rtl818x_rf_ops` are visible through includers. It also assumes `rtl8180_write_phy()` is declared by the rtl8180 private header.

## Integration Points
`rtl8225se.c` implements most declared functions and uses the constants during RF power sequencing. The rtl8180 device code consumes `rtl8187se_detect_rf()` and the returned RF ops table. The `rtl8225se_rf_conf_erp()` prototype advertises an ERP hook even though this listed implementation file does not define it, so integration depends on matching driver objects.

## Risks
The header exposes hardware constants without documenting bit fields, making accidental substitutions risky. Inline CCK/OFDM selection depends on the shared `rtl8180_write_phy()` encoding contract. Any mismatch between prototypes and compiled objects would surface as build/link failures.

## Test/Build Signals
Successful compilation verifies the inline helpers and prototypes against the rtl8180 and rtl8225se implementation. Runtime validation is indirect through RF initialization, CCK/OFDM PHY programming, channel tuning, and radio stop behavior on RTL8187SE hardware.
