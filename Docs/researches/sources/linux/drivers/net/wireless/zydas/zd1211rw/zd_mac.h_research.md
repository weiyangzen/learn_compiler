# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_mac.h

## Purpose
`zd_mac.h` defines the ZD1211RW MAC-facing data formats and private mac80211 state. It documents firmware control-set fields, proprietary ZD rate encodings, RX PLCP/status trailers, TX retry-failure status, regulatory constants, and public MAC APIs.

## Important APIs and Data Structures
Key packed hardware structures are `struct zd_ctrlset`, `struct rx_length_info`, `struct rx_status`, `struct tx_status`, `struct ofdm_plcp_header`, and `struct cck_plcp_header`. Runtime structures include `struct tx_retry_rate`, `struct housekeeping`, `struct beacon`, and `struct zd_mac`. Constants define CCK/OFDM rates, short preamble, control flags, RX error bits, decryption types, and regulatory domain IDs. Public functions cover hardware allocation, preinit/init, clear, RX, TX completion/failure, start/stop, and settings restoration.

## Control Flow
The header encodes the packet contract used by `zd_mac.c` and `zd_usb.c`: transmitted frames are prepended with `struct zd_ctrlset`; received USB payloads contain a PLCP prefix and end with `struct rx_status`; multi-frame USB packets may end with `struct rx_length_info`. Inline converters map between `ieee80211_hw`, `zd_mac`, `zd_chip`, and `zd_usb`.

## Dependencies
It includes Linux kernel and mac80211 headers plus `zd_chip.h`. Because `struct zd_mac` embeds `struct zd_chip`, changes in chip state layout flow directly into mac80211 private allocation size.

## Integration Points
`zd_usb.c` reads `rx_length_info`, uses `USB_MAX_EP_INT_BUFFER` through `zd_mac` interrupt buffers, and invokes MAC callbacks. `zd_chip.c` uses `zd_chip_to_mac()` for permanent MAC address and wiphy firmware version updates. `zd_mac.c` is the primary implementation consumer.

## Risks
Packed structures must match firmware wire layout exactly; padding or endian changes would break TX/RX. Rate constants combine modulation and firmware-specific pure-rate encodings, so confusing PLCP values with ZD rates is easy. `struct zd_mac` contains multiple synchronization domains: `lock`, `intr_lock`, chip mutex, sk_buff queue locks, workqueue callbacks, and mac80211 callbacks.

## Test/Build Signals
Build checks should catch packed structure declarations and mac80211 API drift. Runtime validation should confirm correct rate index reporting, RX status parsing, ACK filtering, AP beacon state, and safe teardown of delayed work and queued SKBs.
