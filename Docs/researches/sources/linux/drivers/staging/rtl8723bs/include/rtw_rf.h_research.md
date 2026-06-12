# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_rf.h

## Purpose
Defines RF and regulatory constants for channel sets, rates, slot time, country codes, capability bits, preamble, channel width, and channel offset.

## Important APIs/Data Structures
`struct regulatory_class` describes start frequency, channel set, CCK/OFDM power, TX power limit, channel spacing, and modem. Enums define capability bits (`cESS`, `cIBSS`, privacy, QoS, short slot, etc.), preamble modes, `enum channel_width`, `enum extchnl_offset`, and additional RF/channel constants. Macros define 2.4 GHz channel counts and prime-channel offsets.

## Control Flow
Regulatory and MLME code use these definitions to build supported channel lists, evaluate BSS capabilities, choose slot/preamble behavior, and configure channel width/offset for PHY/HAL.

## Dependencies
Uses driver integer aliases and shared `BIT*` macros. It is referenced by PHY config, MLME extension, and IEEE80211 rate/channel helpers.

## Integration Points
Feeds `hal_phy_cfg.h` bandwidth APIs, `rtw_mlme_ext.h` channel plans, `ieee80211.h` network type/rate handling, and TX descriptor bandwidth/side-channel mapping.

## Risks
Regulatory definitions are simplified and mostly 2.4 GHz for this chip. Channel width/offset mistakes can cause interoperability or compliance issues. Country-code placeholders for Europe/Japan are noted as temporary.

## Test/Build Signals
Runtime signals include valid channel list generation, correct 20/40 MHz operation, and association with B/G/N APs using appropriate capabilities.
