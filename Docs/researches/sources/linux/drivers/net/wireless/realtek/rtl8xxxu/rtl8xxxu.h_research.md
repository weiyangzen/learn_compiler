# Research: sources/linux/drivers/net/wireless/realtek/rtl8xxxu/rtl8xxxu.h

## Purpose
`rtl8xxxu.h` is the main shared interface header for the `rtl8xxxu` USB driver. It defines debug flags, USB command constants, TX page allocation constants, supported chip IDs, descriptor layouts, PHY statistics layouts, EFUSE layouts, firmware/H2C command formats, and the core driver-private data model used by chip-specific implementations.

## Important APIs/Data Structures
Key enums include `enum rtl8xxxu_rtl_chip` for supported chip identifiers, `enum rtl8xxxu_rx_type`, `enum rtl8xxxu_rx_desc_enc`, `enum rtl8xxxu_rfpath`, and H2C command enums for older 8723a-style and newer 8723b-style firmware commands.

Important descriptor and hardware structures include `struct rtl8xxxu_rxdesc16`, `struct rtl8xxxu_rxdesc24`, `struct rtl8xxxu_txdesc32`, and `struct rtl8xxxu_txdesc40`, plus descriptor bit macros such as `TXDESC_OWN`, `TXDESC_QUEUE_*`, `TXDESC40_USE_DRIVER_RATE`, and retry/rate masks. PHY and RF reporting is modeled with `struct phy_rx_agc_info`, `struct rtl8723au_phy_stats`, and `struct jaguar2_phy_stats_type*`.

Configuration data includes chip-specific EFUSE structures such as `struct rtl8723au_efuse`, `struct rtl8192cu_efuse`, `struct rtl8723bu_efuse`, `struct rtl8192eu_efuse`, `struct rtl8188fu_efuse`, `struct rtl8188eu_efuse`, `struct rtl8710bu_efuse`, and `struct rtl8192fu_efuse`. Small register table entries (`rtl8xxxu_reg8val`, `rtl8xxxu_reg32val`, `rtl8xxxu_rfregval`) support scripted register programming.

## Control Flow
The header does not execute code, but it shapes control flow in the driver. RX paths interpret USB payloads through RX descriptor structs, classify packets as data/C2H/error, and parse PHY statistics. TX paths fill 32-byte or 40-byte descriptors, select queues, encode rates, and request firmware TX reports. Initialization paths parse EFUSE blocks, load firmware with `rtl8xxxu_firmware_header`, and send H2C commands through `struct h2c_cmd`.

## Dependencies
This header includes Linux and mac80211 interfaces: `<linux/average.h>`, `<linux/usb.h>`, and `<net/mac80211.h>`. It depends on kernel endian types (`__le16`, `__le32`), bitfield packing, `ETH_ALEN`, and the includer environment for helpers such as `BIT` and `GENMASK`.

## Integration Points
The file is consumed by `rtl8xxxu` core and chip files that implement USB control transfers, firmware loading, EFUSE parsing, rate control, TX/RX descriptor construction, PHY statistics conversion, and per-chip operations. Its data structures bridge mac80211 concepts to Realtek firmware and hardware contracts.

## Risks
The highest risks are ABI-like layout errors. Descriptor and EFUSE structs must match hardware byte layouts, including endian-specific bitfields and packed members. A wrong descriptor bit can break TX/RX, while a wrong EFUSE offset can misread MAC addresses, power tables, RF options, or USB IDs. The file supports many related chip generations, so fields with generation-specific meanings must be handled by chip-specific code rather than assumed universal.

## Test/Build Signals
Build coverage should include the `rtl8xxxu` module on the target architecture because bitfield branches depend on endianness. Runtime signals include successful firmware download, correct MAC/EFUSE parsing, working association, TX/RX traffic over all queues, C2H/H2C command exchange, and rate/PHY reporting that mac80211 accepts without warnings.
