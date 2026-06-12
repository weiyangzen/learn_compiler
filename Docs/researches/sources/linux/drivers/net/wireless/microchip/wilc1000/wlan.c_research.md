# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/wlan.c

## Purpose
This file is the bus-independent WILC WLAN core. It manages TX/RX queues, access-category scheduling, TCP ACK filtering, chip wake/sleep handshakes, interrupt dispatch, firmware download/start/stop, configuration WID transactions, chip identification, NVM MAC loading, and common initialization/cleanup buffers.

## Important APIs/Data Structures
The code operates on `struct wilc`, `struct wilc_vif`, `struct txq_entry_t`, `struct rxq_entry_t`, `struct txq_handle`, and `struct wilc_hif_func`. Important public functions include `wilc_wlan_init()`, `wilc_wlan_firmware_download()`, `wilc_wlan_start()`, `wilc_wlan_stop()`, `wilc_wlan_txq_add_net_pkt()`, `wilc_wlan_txq_add_mgmt_pkt()`, `wilc_wlan_handle_txq()`, `wilc_handle_isr()`, `wilc_send_config_pkt()`, `wilc_get_chipid()`, and `wilc_load_mac_from_nv()`.

## Control Flow
Initialization ensures HIF is active, reads chip ID, allocates VMM/TX/RX buffers, and programs boot selection through `init_chip()`. TX enqueue classifies packets into WMM access categories, optionally filters redundant TCP ACKs, and wakes the TX worker via `txq_event`. `wilc_wlan_handle_txq()` requests VMM space, builds firmware TX headers and packed frame data, submits block TX, and completes per-packet callbacks. Interrupt handling reads common interrupt status, clears RX VMM interrupts, block-reads RX data, queues it, and parses config, management, or network frames. Config transactions batch WIDs into a config frame, enqueue it, wait for `cfg_event`, and parse results from `wlan_cfg.c`.

## Dependencies
The file depends on Ethernet/IP/TCP header helpers, DSCP helpers, WILC cfg80211 callbacks, firmware WID definitions, and a populated HIF operation table from SDIO or SPI. It calls higher layers for frame delivery and events: `wilc_frmw_to_host()`, `wilc_wfi_mgmt_rx()`, `wilc_mac_indicate()`, and async info/scan/network handlers from the common driver.

## Integration Points
SDIO and SPI drivers both call this core through `wilc_hif_func`. cfg80211/netdev code calls its TX queue and config APIs. Firmware image loading code feeds `wilc_wlan_firmware_download()`, while power-management paths call `host_sleep_notify()` and `host_wakeup_notify()`. WID transaction APIs bridge cfg80211 operations to firmware commands.

## Risks
The file is concurrency-heavy: TX queue spinlocks, `txq_add_to_head_cs`, RX mutex, HIF mutex, completions, and interrupt context all interact. TX buffer packing depends on firmware VMM sizes and offsets; bad size accounting can corrupt adjacent frames. Config waits use a fixed timeout and only complete when sequence numbers match. Chip-specific WILC1000/WILC3000 wake and boot paths use different registers and failure semantics.

## Test/Build Signals
Important signals are successful firmware download/start, interface bring-up, TX/RX traffic under all access categories, management frame delivery, scan/connect config commands completing before timeout, clean suspend/resume wake notifications, and successful unload cleanup without leaked queued SKBs or stale HIF state.
