# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800usb.c

## Purpose
`rt2800usb.c` binds RT2800 common logic to USB devices. It implements USB-specific queue control, asynchronous TX status polling, firmware autorun detection/upload, USB DMA setup, TXINFO/RXINFO descriptor handling, EEPROM source selection, mac80211/rt2x00 operation tables, queue sizing, and a large USB device ID table.

## Important APIs/Data Structures
Key routines include `rt2800usb_start_queue()`, `rt2800usb_stop_queue()`, TX status helpers around `TX_STATUS_READING`, `rt2800usb_autorun_detect()`, `rt2800usb_write_firmware()`, `rt2800usb_init_registers()`, `rt2800usb_enable_radio()`, `rt2800usb_set_device_state()`, `rt2800usb_write_tx_desc()`, `rt2800usb_get_tx_data_len()`, `rt2800usb_work_txdone()`, `rt2800usb_fill_rxdone()`, `rt2800usb_read_eeprom()`, `rt2800usb_probe_hw()`, and `rt2800usb_queue_init()`. Important static tables are `rt2800usb_mac80211_ops`, `rt2800usb_rt2800_ops`, `rt2800usb_rt2x00_ops`, `rt2800usb_ops`, and `rt2800usb_device_table`.

## Control Flow
USB probe calls `rt2x00usb_probe()` with `rt2800usb_ops`. Firmware loading detects autorun mode; if not autorun, it selects one 4 KiB half of `rt2870.bin` based on chip type, writes it to the firmware base, clears mailbox registers, and switches the device into firmware mode. Radio-on wakes the MCU, waits briefly, enables USB DMA bulk RX/TX, and calls common RT2800 radio enable. TX DMA completion starts delayed/asynchronous reads of `TX_STA_FIFO`; valid statuses enter `txstatus_fifo` and schedule TX done work, while timeout paths synthesize completions through common RT2800 TX done helpers. RX completion removes RXINFO, validates length, reads trailing RXD, propagates CRC/cipher/L2PAD flags, trims the skb, and calls `rt2800_process_rxwi()`.

## Dependencies
The file depends on Linux USB APIs, `rt2x00usb` register/vendor-request helpers, RT2800 common code, RT2800 USB descriptor macros, mac80211, hrtimers, kfifo, and workqueues. Hardware crypto can be disabled with `nohwcrypt`.

## Integration Points
USB register access fills the `rt2800_ops` transport table, while USB queue and lifecycle callbacks fill `rt2x00lib_ops`. `MODULE_DEVICE_TABLE(usb, ...)` controls hotplug binding. `MODULE_FIRMWARE(FIRMWARE_RT2870)` integrates with firmware packaging. The `disable_hub_initiated_lpm` flag integrates with USB core power behavior.

## Risks
Asynchronous TX status polling is race-prone; the code explicitly rechecks after clearing `TX_STATUS_READING`. Bad RX packet length descriptors are forced to zero to prevent buffer misuse. Firmware section selection is chip-dependent. USB frame layout combines TXINFO/RXINFO, TXWI/RXWI, payload padding, trailing RXD, and USB end padding, so size or offset mistakes can corrupt frames. The large ID table is config-gated; missing IDs prevent binding, while unsupported IDs can bind unstable hardware.

## Test/Build Signals
Build with `CONFIG_RT2800USB` and optional chip-family configs. Runtime signals include USB hotplug binding, firmware load or autorun skip, successful register reset, USB DMA enable, TX statuses draining after DMA completion, RX length validation without repeated errors, beacon queue operation, and clean suspend/resume/disconnect through `rt2x00usb` callbacks.
