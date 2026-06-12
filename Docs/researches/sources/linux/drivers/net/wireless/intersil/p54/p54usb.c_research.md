# Research: sources/linux/drivers/net/wireless/intersil/p54/p54usb.c

## Purpose
This file implements the USB transport for Prism54 p54 mac80211 devices. It binds USB ids, identifies NET2280 bridge versus ISL3887 hardware, loads matching firmware, uploads it with hardware-specific protocols, initializes RX URBs, translates TX frames to USB transfers, and handles USB reset, suspend, resume, and disconnect.

## Important APIs/Data Structures
The module registers `p54u_driver` through `module_usb_driver`. Key entry points are `p54u_probe`, `p54u_disconnect`, `p54u_pre_reset`, `p54u_post_reset`, `p54u_suspend`, and `p54u_resume`. RX/TX helpers include `p54u_init_urbs`, `p54u_rx_cb`, `p54u_tx_lm87`, and `p54u_tx_net2280`.

The USB id table `p54u_table` enumerates supported devices. `p54u_fwlist` maps `enum p54u_hw_type` values to firmware interface ids and firmware file names. The implementation uses `struct p54u_priv` from `p54usb.h`, `struct net2280_reg_write/read`, `struct lm87_tx_hdr`, `struct net2280_tx_hdr`, and `struct x2_header`.

## Control Flow
Probe allocates common p54 state with `p54_init_common`, stores USB interface data, initializes queues and anchors, counts endpoint addresses, and selects either the ISL3887 path or the NET2280 bridge path. It then starts asynchronous firmware loading with `request_firmware_nowait`.

The firmware callback parses the firmware, verifies the firmware interface against the detected hardware, uploads firmware, opens RX URBs, reads EEPROM through the common p54 path, stops URBs again, and finally registers the mac80211 device. ISL3887 upload escapes ROM boot protocol bytes, sends an X2 header and CRCs, waits for boot acknowledgements, and starts firmware. NET2280 upload programs bridge/device registers, pushes firmware blocks over bulk data, triggers device DMA for each block, and then performs a RAM boot and INIT interrupt handshake.

Runtime RX is a ring of anchored bulk URBs backed by SKBs. The RX callback strips transport headers, calls common `p54_rx`, either reuses the SKB or allocates a replacement, and resubmits the URB. TX adds LM87 or NET2280 transport headers and submits one or two URBs, freeing the SKB on completion when required.

## Dependencies
The file depends on Linux USB core, firmware loader, mac80211, CRC32, PCI register constants, SKB APIs, and p54 common APIs from `p54.h` and `lmac.h`. NET2280 constants and p54 USB data layouts are supplied by `p54usb.h`.

## Integration Points
The file is the bus glue between USB hardware and the p54 common mac80211 implementation. It calls common hooks such as `p54_parse_firmware`, `p54_read_eeprom`, `p54_register_common`, `p54_unregister_common`, `p54_rx`, and `p54_free_skb`, and fills `priv->common.open`, `stop`, `tx`, `tx_hdr_len`, and firmware upload callbacks.

## Risks
Firmware upload is highly hardware-specific and depends on exact ordering, delays, endian conversion, and USB endpoint behavior. RX callback resubmission runs in atomic context, so allocation failures can shrink the RX pool. Disconnect waits for asynchronous firmware completion, and the callback may release the USB interface on failure, so lifetime ordering is delicate. The source snapshot also shows apparent textual anomalies near `p54u_stop` and `p54u_load_firmware_cb`; those would be direct build blockers if present in the compiled tree.

## Test/Build Signals
Build with `CONFIG_P54_USB` and firmware loader support, checking that `isl3886usb` and `isl3887usb` firmware declarations resolve. Runtime signals include successful probe for both endpoint layouts, correct rejection of wrong firmware interface ids, successful EEPROM read and mac80211 registration, RX URB refill after traffic, TX completion freeing SKBs, and reset/resume re-uploading firmware without stale URBs.
