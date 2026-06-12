# Research: sources/linux/drivers/net/wireless/realtek/rtw89/txrx.h

## Purpose
This header centralizes rtw89 TX/RX descriptor bit definitions, rate decoding helpers, PHY status layouts, and software queue/channel enums. It is the shared contract between descriptor fill/query code, bus transports, and core TX/RX processing.

## Important APIs/Data Structures
Important inline helpers include `rtw89_get_data_rate_mode()`, `rtw89_get_data_not_ht_idx()`, `rtw89_get_data_ht_mcs()`, `rtw89_get_data_mcs()`, `rtw89_get_data_ht_nss()`, `rtw89_get_data_nss()`, `rtw89_core_get_qsel()`, `rtw89_core_get_qsel_mgmt()`, and `rtw89_core_get_tid_indicate()`. Data structures include `struct rtw89_rxinfo_user`, `struct rtw89_rxinfo`, `struct rtw89_phy_sts_hdr`, `struct rtw89_phy_sts_hdr_v2`, `struct rtw89_phy_sts_iehdr`, `struct rtw89_phy_sts_ie00`, `struct rtw89_phy_sts_ie00_v2`, `struct rtw89_phy_sts_ie01`, and `struct rtw89_phy_sts_ie01_v2`. Enums define TX channels, RX channels, and TX queue selectors.

## Control Flow
The file has mostly declarative flow. TX code fills descriptor dwords using AX or BE field masks, chooses a DMA channel from `enum rtw89_tx_channel`, and chooses firmware queue selectors using the inline helpers. RX code parses descriptor dwords and optional PHY/RX info structures using the masks defined here. Rate decoding helpers branch on `chip_gen` to interpret AX versus BE encodings.

## Dependencies
The header depends on `debug.h`, kernel bitfield macros, endian-aware packed structures, and core rtw89 types reached indirectly by included headers. The helpers assume valid `rtw89_dev`, chip information, TX request, and vif-link fields.

## Integration Points
USB, PCI, core TX descriptor fill routines, RX descriptor query routines, rate reporting, PHY status parsing, and queue mapping code all consume this header. `RTW89_TXCH_CH12` is explicitly the firmware-command channel and is handled specially by transports such as USB.

## Risks
Descriptor fields differ between AX and BE generations; using the wrong mask corrupts TX/RX metadata. Some bit definitions alias names across hardware versions, so call sites must choose the right generation path. Queue selection helpers warn and fall through on unexpected TIDs, which prevents crashes but may mask upstream classification bugs.

## Test/Build Signals
Build signals are broad because descriptor users will fail quickly on missing masks or enum values. Runtime signals include successful TX descriptor submission, RX descriptor parsing without size/offset errors, correct data-rate reporting, and absence of queue-selection warnings for normal TIDs.
