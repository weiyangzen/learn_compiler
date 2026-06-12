# Research: sources/linux/drivers/net/usb/asix_common.c

## Purpose
`asix_common.c` implements shared ASIX USB Ethernet helper logic used by multiple AX8817X variants. It wraps vendor control transfers, performs ASIX RX/TX USB framing, manages multicast filters, provides MDIO and phylib bus operations, and implements common WOL, EEPROM, and MAC-address operations.

## Important APIs/Data Structures
- `asix_read_cmd()`, `asix_write_cmd()`, and `asix_write_cmd_async()` wrap usbnet vendor control transfers with PM/no-PM selection and error logging.
- `asix_rx_fixup_internal()` is the reusable stateful deframer for ASIX's 32-bit length/complement packet headers and multi-frame URBs.
- `asix_tx_fixup()` prepends the ASIX 32-bit length/complement header and appends optional padding for maxpacket alignment.
- `asix_sw_reset()`, `asix_read_rx_ctl()`, `asix_write_rx_ctl()`, `asix_read_medium_status()`, `asix_write_medium_mode()`, and `asix_write_gpio()` are hardware register helpers.
- `asix_mdio_read/write()` and `asix_mdio_bus_read/write()` expose MII access both through legacy `mii_if_info` and `mii_bus`.
- `asix_get_wol()`, `asix_set_wol()`, EEPROM helpers, `asix_set_multicast()`, and `asix_set_mac_address()` back netdev and ethtool callbacks.

## Control Flow
Control-transfer helpers choose `usbnet_*_cmd` or `usbnet_*_cmd_nopm` based on the `in_pm` argument, enforce short-read handling, and log failures. MDIO reads/writes take `dev->phy_mutex`, switch the device into software MII mode with retry/polling of `AX_HOST_EN`, issue MII register access, switch back to hardware MII mode, and unlock.

The RX path begins in a minidriver's `rx_fixup` callback. `asix_rx_fixup_internal()` validates or reconstructs the ASIX data header, allocates a netdev skb for each Ethernet frame, copies frame bytes possibly across URBs, handles 16-bit padding alignment, returns complete frames with `usbnet_skb_return()`, and resets state on synchronization errors. `asix_rx_fixup_common_free()` discards any partial skb during unbind.

The TX path in `asix_tx_fixup()` ensures room for a four-byte header and possible four-byte pad, copies/expands if needed, writes length and inverted length, appends pad when the USB transfer would otherwise end exactly at maxpacket, and sets usbnet TX stats.

## Dependencies
This file depends on definitions from `asix.h`, usbnet command and skb helpers, CRC32 multicast hashing, ethtool WOL/EEPROM structures, MII register semantics, `dev->phy_mutex`, and netdevice address/MC list APIs.

## Integration Points
`asix_devices.c` and `ax88172a.c` call these helpers from bind, reset, link, PM, netdev, and ethtool callbacks. The `mii_bus` wrappers integrate AX88772 and AX88172A with phylib/phylink. The RX/TX fixups are plugged into usbnet `struct driver_info` records.

## Risks
RX deframing is the main correctness and security risk because malformed or truncated URBs can desynchronize length headers, leak partial frames, or overrun expected MTU boundaries if checks regress. MDIO switching can fail during disconnect or PM, and callers do not always check negative medium-status reads. EEPROM writes require magic validation but can still alter device identity permanently. `asix_set_mac_address()` refuses changes while running but uses asynchronous USB writes, so error reporting is limited.

## Test/Build Signals
Build signals include successful `asix.o` linkage and no prototype drift against `asix.h`. Runtime tests should cover ASIX multi-packet RX, split RX headers across URBs, truncated/bad header rejection, TX maxpacket padding, multicast/promiscuous/allmulti modes, MDIO reads through both legacy and `mii_bus` paths, WOL toggles, EEPROM read/write with magic, and MAC address change while down.
