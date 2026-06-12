# Research: sources/linux/drivers/net/wireless/atmel/at76c50x-usb.h

## Purpose
This header defines the hardware protocol, firmware image format, MIB layouts, USB TX/RX framing, regulatory metadata, firmware cache entries, and private driver state used by the Atmel AT76C50x USB wireless driver.

## Important APIs and Data Structures
Important constants include board types, command IDs, command status values, operating modes, MIB IDs, power-management modes, WEP sizes, scan types, defaults, and USB TX padding bounds. Packed protocol structures include `struct at76_command`, `struct at76_rx_buffer`, `struct at76_tx_buffer`, `struct at76_req_scan`, `struct at76_req_join`, `struct at76_req_ibss`, all `mib_*` structures, `struct set_mib_buffer`, and `struct at76_fw_header`.

`union at76_hwcfg` groups board-specific hardware configuration records. `struct fwentry` caches a loaded firmware blob and parsed internal/external firmware pointers. `struct at76_priv` is the core runtime state with USB device/URB fields, work items, RX tasklet, WEP keys, channel/SSID/BSSID state, scan state, regulatory data, firmware/board data, MIB staging buffer, and the owning `ieee80211_hw`.

## Control Flow
The header itself has no executable flow, but its structures define the flow used by the C file: firmware headers are parsed into `fwentry`, hardware config requests populate `at76_priv`, card commands embed an `at76_command` header plus command payload, MIB updates are staged through `set_mib_buffer`, and USB bulk frames carry `at76_tx_buffer`/`at76_rx_buffer` headers before 802.11 payloads.

## Dependencies
The definitions assume kernel networking types such as `ETH_ALEN`, `IEEE80211_MAX_FRAG_THRESHOLD`, `IEEE80211_COUNTRY_STRING_LEN`, `IW_ESSID_MAX_SIZE`, `struct sk_buff`, `struct urb`, `struct usb_device`, and `struct ieee80211_hw`. It is tightly coupled to mac80211, Linux USB, and firmware-loader usage in the implementation.

## Integration Points
The header is the contract between the USB control/bulk protocol and the mac80211-facing driver. It also defines the memory layout expected by Atmel firmware for startup configuration, WEP configuration, scan/join commands, and firmware download metadata.

## Risks
Many structures are packed hardware ABI records, so field order, size, and endianness are fragile. Several lengths are fixed by old firmware behavior, especially WEP key arrays, SSID buffers, MIB fields, and maximum 802.11 frame buffers. `struct at76_priv` mixes fields touched from workqueues, tasklets, callbacks, and mac80211 paths, making locking discipline important in users of the header.

## Test and Build Signals
Build failures in this header usually indicate missing wireless/USB kernel APIs or ABI drift in counted-array and packed-structure annotations. Runtime validation comes indirectly from successful hardware-config reads, firmware parsing, command completion, MIB updates, and correct TX/RX frame interpretation.
