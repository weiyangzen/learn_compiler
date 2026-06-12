# Research: sources/linux/drivers/net/wireless/realtek/rtl818x/rtl8180/rtl8225se.c

## Purpose
This file implements RTL8225-SE radio support for the RTL8187SE variant in the PCI-oriented rtl8180 driver family. It owns RF register access over the RTL8187SE three-wire interface, RF/BB initialization, transmit power programming, channel changes, and radio stop sequencing.

## Important APIs/Data Structures
The exported API is the `rtl8187se_detect_rf()` selector plus the `rtl8225se_rf_init()`, `rtl8225se_rf_stop()`, and `rtl8225se_rf_set_channel()` operations installed in `rtl8225se_ops`. Internal tables include `RF_GAIN_TABLE`, `cck_ofdm_gain_settings`, `rtl8225se_chan`, `ZEBRA_AGC`, and `OFDM_CONFIG`. The implementation works through `struct rtl8180_priv`, `struct rtl818x_rf_ops`, and register access helpers from the rtl8180 core.

## Control Flow
RF access funnels through `rtl8187se_three_wire_io()`, which waits for command bits to clear, writes command/data registers, triggers read or write mode, and returns read data from `SI_DATA_REG`. Initialization probes page-1 RF version registers, writes page-0/page-1 RF defaults, loads RF gain and Zebra AGC tables, configures CCK/OFDM PHY values, handles optional crystal calibration from `priv->xtal_*`, turns RF and baseband on, and sets initial gain. Channel changes compute the mac80211 channel, program per-channel CCK/OFDM power, write the channel synthesizer value, verify the write, and delay for settling. Stop disables OFDM paths, zeros RF registers, and powers analog blocks down.

## Dependencies
The file depends on `net/mac80211.h`, `rtl8180.h`, and `rtl8225se.h`. It uses `rtl818x_ioread*()`, `rtl818x_iowrite*()`, `rtl8180_write_phy()`, `rtl8180_set_anaparam()`, `rtl8180_set_anaparam2()`, delay helpers, and mac80211 channel conversion.

## Integration Points
The rtl8180 device code uses the returned `struct rtl818x_rf_ops` to initialize, stop, and retune the RTL8187SE RF. EEPROM channel `hw_value` fields provide power indexes consumed here. The shared `rtl818x_csr` register map supplies non-standard RTL8187SE addresses through `REG_ADDR*()` and `SW_3W_*` macros.

## Risks
The code relies on many undocumented magic values and precise sleeps. Invalid channels would index `priv->channels[channel - 1]` and `rtl8225se_chan` directly. Three-wire I/O logs command-busy errors but still continues. Pointer casts of local integers to `u8 *` assume alignment and endian behavior matching the target platform.

## Test/Build Signals
Build coverage comes from compiling the rtl8180 driver with RTL8187SE support. Runtime signals include `wiphy_info()` messages for RF cut detection and crystal calibration, and `wiphy_err()` reports for stuck three-wire command bits or unsupported transfer lengths. Functional validation requires association and channel switching on RTL8187SE hardware.
