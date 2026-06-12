# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/trx.h

## Purpose
This header defines the RTL8192CU USB TRX descriptor and aggregation contract. It supplies USB URB counts, buffer sizes, RX aggregation constants, descriptor bit accessors, driver-info layout, endpoint queue bits, and prototypes for the USB TRX implementation.

## Important APIs/Data Structures
Key constants include `RTL92C_NUM_RX_URBS`, `RTL92C_NUM_TX_URBS`, `RTL92C_SIZE_MAX_RX_BUFFER`, `RX_DRV_INFO_SIZE_UNIT`, `TX_SELE_HQ`, `TX_SELE_LQ`, `TX_SELE_NQ`, `RTL_USB_TX_AGG_NUM_DESC`, and RX aggregation timeout/page/block settings. `enum usb_rx_agg_mode` names aggregation modes. `struct rx_drv_info_92c` describes PHY driver-info bytes. Inline helpers decode RX descriptor fields and set TX descriptor fields including aggregation, NAV, security, bandwidth, rate fallback, and checksum.

## Control Flow
The header itself has no runtime flow. `trx.c` uses these helpers to parse USB RX descriptors and build USB TX descriptors before handing skbs to the USB transport.

## Dependencies
The header depends on Linux endian/bit helpers and mac80211/USB types visible through including source files. Prototypes depend on `struct ieee80211_hw`, `struct rtl_stats`, `struct rtl_tcb_desc`, `struct urb`, and skb queues.

## Integration Points
`trx.c`, `hw.c`, and `sw.c` consume the constants and prototypes. USB interface configuration in `sw.c` uses the URB and RX buffer constants. Hardware queue initialization in `hw.c` uses TX endpoint selection bits.

## Risks
Descriptor bit definitions are hardware ABI. The CU USB descriptor differs from the CE PCI descriptor by fields such as packet offset, aggregation enable, NAV use, and checksum, so cross-family copying is risky. RX buffer sizing must accommodate aggregation or large frames.

## Test/Build Signals
Compile coverage validates prototype use. Runtime signals include stable USB RX under aggregation, correct TX descriptor checksums, working endpoint queue selection, and no skb length warnings in RX processing.
