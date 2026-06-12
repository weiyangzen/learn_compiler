# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/sdio.c

## Purpose

`sdio.c` is the SDIO bus implementation for the Marvell/NXP `mwifiex` wireless driver. It binds supported SDIO device IDs to per-chip register/firmware descriptions, registers the card with the common mwifiex core, downloads firmware, initializes SDIO ports and interrupts, and moves command, event, and data packets between host memory and the card.

The file is the transport boundary between the Linux MMC/SDIO subsystem and the mwifiex firmware protocol. It also owns SDIO-specific multi-port aggregation, firmware dump collection, suspend/resume hooks, card reset, and SDIO-specific `mwifiex_if_ops` callbacks.

## Important APIs and Data Structures

- `mwifiex_sdio_probe()` allocates and initializes `struct sdio_mmc_card`, enables the SDIO function, copies chip capability data from `struct mwifiex_sdio_device`, and calls `mwifiex_add_card()`.
- `mwifiex_sdio_remove()` waits for firmware setup completion, optionally sends shutdown commands, then removes the adapter through `mwifiex_remove_card()`.
- `mwifiex_sdio_suspend()` and `mwifiex_sdio_resume()` integrate with MMC power management and mwifiex host-sleep/deep-sleep logic.
- `mwifiex_write_reg()`, `mwifiex_read_reg()`, `mwifiex_write_data_sync()`, and `mwifiex_read_data_sync()` are the low-level register and CMD53 memory transfer wrappers around `sdio_writeb()`, `sdio_readb()`, `sdio_writesb()`, and `sdio_readsb()`.
- `mwifiex_init_sdio_ioport()` and `mwifiex_init_sdio_new_mode()` establish the function I/O port model and enable interrupt auto-reset/new-mode command-port behavior.
- `mwifiex_prog_fw_w_helper()` performs helper-driven firmware download by polling card-ready bits, reading firmware-request lengths from base registers, handling helper CRC retry indication, and writing aligned blocks.
- `mwifiex_process_int_status()` consumes latched interrupt bits, updates read/write port bitmaps, receives command-port packets, and drains upload data ports.
- `mwifiex_sdio_host_to_card()` adds the SDIO transport header and sends command/data packets, using `mwifiex_host_to_card_mp_aggr()` for multi-port TX aggregation.
- `mwifiex_sdio_card_to_host()` reads one packet and validates packet length/type before passing it to `mwifiex_decode_rx_packet()`.
- `mwifiex_sdio_card_to_host_mp_aggr()` and `mwifiex_deaggr_sdio_pkt()` implement RX aggregation and split aggregate buffers back into skb packets.
- `sdio_ops` is the exported transport vtable consumed by the mwifiex core. It provides firmware, interrupt, data path, reset, dump, and completion callbacks.

The key local data is the chip register tables (`mwifiex_reg_sd87xx`, `mwifiex_reg_sd8897`, `mwifiex_reg_sd8977`, `mwifiex_reg_sd8997`, `mwifiex_reg_sd8887`, `mwifiex_reg_sd89xx`) and device descriptors (`mwifiex_sdio_sd8786`, `mwifiex_sdio_sd8787`, `mwifiex_sdio_sd8797`, `mwifiex_sdio_sd8897`, `mwifiex_sdio_sd8977`, `mwifiex_sdio_sd8978`, `mwifiex_sdio_sd8997`, `mwifiex_sdio_sd8887`, `mwifiex_sdio_sd8987`, `mwifiex_sdio_sd8801`). These descriptors feed firmware names, aggregation sizes, port counts, new-mode capability, firmware dump support, extended scan support, auto-TDLS support, and host-MLME capability into the runtime card state.

## Control Flow

Probe starts in the SDIO driver table through `mwifiex_sdio_probe()`. The function allocates `struct sdio_mmc_card`, initializes `fw_done`, assigns `func`, enables the SDIO function under `sdio_claim_host()`, validates device-tree compatibility when present, and calls `mwifiex_add_card(card, &card->fw_done, &sdio_ops, MWIFIEX_SDIO, &func->dev)`. After this point the common mwifiex core drives the rest of initialization through `sdio_ops`.

Firmware initialization flows through `mwifiex_init_sdio()`, `mwifiex_check_winner_status()`, `mwifiex_check_fw_status()`, `mwifiex_sdio_dnld_fw()`, and `mwifiex_prog_fw_w_helper()`. Port setup reads the card I/O port registers in legacy mode or switches to `MEM_PORT` and command-port length registers in new mode. The interrupt mask and auto re-enable bits are programmed before normal traffic starts.

Interrupt handling begins in `mwifiex_sdio_interrupt()`, which wakes power-save state when needed, reads MP registers with `mwifiex_interrupt_status()`, merges the interrupt bits into `adapter->int_status` under `int_lock`, and invokes `mwifiex_main_process()`. The main process later calls `mwifiex_process_int_status()`, which clears the latched status, updates `mp_wr_bitmap` for download-ready interrupts, clears `cmd_sent`/`data_sent` where appropriate, reads upload-ready bitmaps, chooses ports with `mwifiex_get_rd_port()`, validates receive lengths, and reads packets or aggregate buffers.

Transmit starts at `mwifiex_sdio_host_to_card()`. It writes the two-word SDIO header into the skb payload, selects `CTRL_PORT` or a data port, rounds the transfer to SDIO block size, and uses multi-port aggregation unless disabled or targeting the control/command port. On error it restores command/data state and, for data, restores the write port bitmap.

Receive packets are classified by `mwifiex_decode_rx_packet()`. Data packets are either queued to `adapter->rx_data_q` or passed directly to `mwifiex_handle_rx_packet()`. Command responses are either stored in `adapter->curr_cmd->resp_skb` or copied into `adapter->upld_buf` for sleep-confirm/no-current-command cases. Events set `adapter->event_cause`, copy bounded event body bytes, mark `event_received`, and retain `adapter->event_skb`.

Removal and power flows are separate. Suspend waits for `fw_done`, requires `MMC_PM_KEEP_POWER`, enables wake, requests firmware host sleep, sets `MWIFIEX_IS_SUSPENDED`, and clears host-sleep-enabling state. Resume clears suspended state, cancels host sleep with a synchronous command, and disables wake. Remove waits for firmware completion, checks firmware status, deauthenticates, disables auto deep sleep, optionally sends firmware shutdown, and removes the card.

## Dependencies

This file depends on Linux SDIO/MMC APIs through `sdio_func`, `sdio_driver`, `sdio_claim_host()`, `sdio_enable_func()`, `sdio_claim_irq()`, `sdio_readb()`, `sdio_writeb()`, `sdio_readsb()`, `sdio_writesb()`, `sdio_set_host_pm_flags()`, and related power-management helpers.

It depends on mwifiex core headers `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `wmm.h`, `11n.h`, and `sdio.h` for adapter/private state, firmware command constants, packet types, debug helpers, allocation helpers, power-save state, aggregation constants, and interface callback definitions.

It also depends on firmware-visible ABI values such as SDIO register offsets, `FIRMWARE_READY_SDIO`, `MWIFIEX_TYPE_DATA`, `MWIFIEX_TYPE_CMD`, `MWIFIEX_TYPE_EVENT`, `MWIFIEX_TYPE_AGGR_DATA`, host interrupt masks, block size, command-port selectors, and firmware dump control registers.

## Integration Points

- SDIO core integration is through `mwifiex_ids`, `MODULE_DEVICE_TABLE(sdio, ...)`, `mwifiex_sdio_pm_ops`, and the `struct sdio_driver mwifiex_sdio`.
- mwifiex core integration is through `mwifiex_add_card()`, `mwifiex_remove_card()`, and `sdio_ops`.
- Firmware loading integrates with common firmware helpers through `mwifiex_sdio_dnld_fw()` and `mwifiex_prog_fw_w_helper()`.
- Packet I/O integrates with common command/event/data processing through `adapter->curr_cmd`, `adapter->event_skb`, `mwifiex_main_process()`, `mwifiex_handle_rx_packet()`, and `mwifiex_process_sleep_confirm_resp()`.
- Power management integrates with host sleep helpers `mwifiex_enable_hs()`, `mwifiex_cancel_hs()`, `mwifiex_enable_wake()`, and `mwifiex_disable_wake()`.
- Device dump and reset integrate through `dev_coredump`, firmware dump register scraping, `mwifiex_drv_info_dump()`, `mwifiex_upload_device_dump()`, and card reset work flags.

## Risks

- SDIO register tables are chip-specific and dense. A wrong offset, bitmap register, mask, or port boundary can break interrupt handling, aggregation, firmware status polling, or firmware dumps for only one device family.
- The data path is sensitive to length validation. `mwifiex_sdio_card_to_host()`, `mwifiex_process_int_status()`, and the aggregation/deaggregation paths must consistently reject packets smaller than `intf_hdr_len`, packets larger than available buffers, and malformed aggregate blocks.
- The aggregation state machines mutate `curr_rd_port`, `curr_wr_port`, bitmaps, packet counts, start ports, and aggregate buffers across interrupts. Error paths must reset or restore this state; otherwise the driver can lose port availability or corrupt subsequent transfers.
- Command and event receive paths share adapter fields (`curr_cmd`, `cmd_resp_received`, `event_received`, `event_skb`, `event_body`). Races with reset, suspend, or firmware dump work can surface as stale skb ownership or lost state if callback ordering changes.
- `mwifiex_write_data_sync()` rejects writes while `MWIFIEX_IS_SUSPENDED` is set, but interrupt and resume paths can still interact with flags and firmware wake state. Any changes around suspend/resume need careful PM testing.
- Firmware download uses helper-provided lengths and retries. Bad bounds or retry handling can either abort valid downloads or repeatedly write an invalid block.
- Firmware dump paths read many registers and memory regions after failure conditions; they must remain bounded and avoid sleeping/locking patterns that conflict with reset or coredump context.

## Test and Build Signals

- Build signals: compile with `CONFIG_MWIFIEX_SDIO` and ensure this file resolves Linux SDIO/MMC symbols, `sdio_ops` members, and all firmware constants/macros from mwifiex headers.
- Probe signals: supported SDIO IDs should bind to `mwifiex_sdio`; DT nodes must match `"marvell,sd8xxx"` or probe returns `-EINVAL`.
- Firmware signals: logs should show firmware image download size, firmware-ready status, I/O port value, and successful function initialization. Firmware names declared via `MODULE_FIRMWARE()` must match installed blobs.
- Interrupt/data signals: command responses should clear `cmd_sent`, data-ready interrupts should update `mp_wr_bitmap`, upload-ready interrupts should drain available read ports, and malformed `rx_len` should be rejected with an error rather than processed.
- Power-management signals: suspend should require `MMC_PM_KEEP_POWER`, enable host sleep, set `MWIFIEX_IS_SUSPENDED`, and resume should cancel host sleep and clear the flag.
- Aggregation signals: run traffic with SDIO multi-port TX/RX aggregation enabled and disabled, including command-port traffic, data traffic, and queue tail cases where `next_pkt_len` forces aggregate flushes.
- Dump/reset signals: triggering coredump/reset should schedule SDIO work once via work flags, collect bounded dump data when supported, and avoid double uploads.
