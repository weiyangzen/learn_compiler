# Research: sources/linux/drivers/net/wireless/intersil/p54/lmac.h

## Purpose
This header defines the p54 LMAC firmware wire protocol: control frame types, common frame headers, RX/TX metadata, scan/setup/key/statistics/power-save structures, queue identifiers, flags, and function prototypes shared by p54 common and bus code.

## Important APIs/data structures
Key definitions include `enum p54_control_frame_types`, `struct p54_hdr`, frame helper macros `GET_REQ_ID()`, `FREE_AFTER_TX()`, `IS_DATA_FRAME()`, and `GET_HW_QUEUE()`, interface IDs, `struct exp_if`, `struct dep_if`, `struct p54_rx_data`, trap/status enums, `struct p54_tx_data`, queue constants, filter bits, `struct p54_setup_mac`, scan bodies, LED/EDCF/statistics/keycache/PSM/group-filter/TIM structures, and public function prototypes such as `p54_tx_80211()`, `p54_tx()`, `p54_scan()`, `p54_setup_mac()`, `p54_set_edcf()`, and `p54_download_eeprom()`.

## Control flow
The header has no executable flow, but it governs how `fwio.c`, `main.c`, bus front ends, and TX/RX code construct and interpret SKBs. Control frames carry `P54_HDR_FLAG_CONTROL`; operation-set control frames are freed after TX; data frames use `struct p54_tx_data` to communicate rates, crypto, queue, power, and retry metadata.

## Dependencies
The header depends on Linux bit macros, endian types, SKB layout assumptions, and p54 shared types. Some structures rely on packed layout because firmware reads and writes them directly.

## Integration points
Every p54 source in this subset includes or relies on this file. Firmware parsing uses interface IDs, firmware I/O uses control payloads, common mac80211 glue uses prototypes and filter flags, and PCI/SPI transports use frame macros to decide ownership and DMA addresses.

## Risks
Protocol layout changes can break firmware compatibility. The SKB helper macros assume `skb->data` points at a valid `struct p54_hdr`; calling them on malformed or non-p54 SKBs would be unsafe. Queue constants are shared with firmware and TX accounting, so reordering them would corrupt scheduling behavior.

## Test/build signals
Build signals include successful compilation of all p54 common and transport objects. Runtime signals include correct firmware command handling, TX completion/free behavior, RX metadata parsing, and absence of malformed-frame warnings in TX/RX paths.
