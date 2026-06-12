# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/usb.h

## Purpose
`usb.h` defines the mwifiex USB transport contract: supported vendor/product IDs, firmware names, endpoint/URB constants, firmware download wire formats, and the per-device/per-URB state containers used by `usb.c`.

## Important APIs/Data Structures
There are no function APIs in this header. Key constants include `USB8XXX_VID`, product IDs for USB8766/8797/8801/8997, boot states `USB8XXX_FW_DNLD` and `USB8XXX_FW_READY`, URB counts, timeout, firmware filenames, firmware download buffer sizes, and firmware block flags. Key structures are `urb_context`, `tx_aggr_tmr_cnxt`, `usb_tx_aggr`, `usb_tx_data_port`, `usb_card_rec`, `fw_header`, `fw_sync_header`, and `fw_data`.

## Control Flow
The header does not contain executable control flow, but its definitions shape the USB driver flow. `usb_card_rec` owns endpoint numbers, pending URB counters, command/data URB contexts, boot state, firmware completion, and data-port aggregation state. `urb_context` lets completion callbacks recover adapter, skb, URB, and endpoint. Firmware download structures describe the block headers exchanged with bootloader firmware.

## Dependencies
It includes `<linux/completion.h>` and `<linux/usb.h>` and references core driver types such as `mwifiex_adapter`, `sk_buff`, atomics, spinlocks, timers, and USB devices/interfaces. It is consumed by `usb.c`.

## Integration Points
`usb.c` uses this header for device matching, endpoint setup, RX/TX URB arrays, TX aggregation, firmware file declaration, boot-state decisions, and firmware block transfer layout. Core mwifiex code indirectly depends on these definitions through the USB `if_ops` implementation.

## Risks
Changing URB counts, endpoint constants, firmware names, or packed firmware headers can break device enumeration, firmware download, or runtime data flow. `FW_DATA_XMIT_SIZE` depends on a local `dlen` identifier at use sites, so it is context-sensitive. `usb_card_rec` stores both command and data endpoint state, so structure layout changes require careful updates in `usb.c`.

## Test/Build Signals
Build validation should cover the USB driver with all referenced fields available. Runtime signals include correct device ID matching, firmware request names, successful boot-state detection, URB allocation/submission counts, firmware download block exchange, and TX aggregation initialization.
