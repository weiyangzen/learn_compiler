# Research: sources/linux/drivers/mmc/host/rtsx_pci_sdmmc.c

## Purpose
`rtsx_pci_sdmmc.c` implements the MMC host driver for Realtek PCIe card-reader SD/MMC slots. It exposes the reader's SD engine as an `mmc_host`, translates MMC core requests into Realtek PCI command batches and DMA transfers, manages card power/clock/voltage, and includes tuning plus SD Express handoff support for newer controllers.

## Important APIs and Data Structures
- `struct realtek_pci_sdmmc` is the per-host state: platform device, parent `struct rtsx_pcr`, `mmc_host`, current request, work item, mutex, clock/timing flags, eject state, DMA scatter-gather bookkeeping, and pre-req DMA cookie fields.
- `realtek_pci_sdmmc_ops` wires the driver into the MMC core through `.pre_req`, `.post_req`, `.request`, `.set_ios`, `.get_ro`, `.get_cd`, `.start_signal_voltage_switch`, `.card_busy`, `.execute_tuning`, and `.init_sd_express`.
- Command helpers (`sd_cmd_set_sd_cmd`, `sd_response_type`, `sd_send_cmd_get_rsp`) encode MMC commands, Realtek response formats, CRC checks, busy timeouts, and response copying.
- Data helpers split small ping-pong-buffer transfers (`sd_read_data`, `sd_write_data`, `sd_normal_rw`) from long ring-buffer DMA transfers (`sd_read_long_data`, `sd_write_long_data`, `sd_rw_multi`).
- Timing helpers (`sd_change_phase`, `sd_tuning_rx`, `sd_search_final_phase`) scan RX phases and choose the center of the largest passing window.

## Control Flow
Probe obtains the parent Realtek PCI controller from platform data, allocates an `mmc_host`, initializes host limits/capabilities, registers the Realtek slot event callback, enables runtime PM, and calls `mmc_add_host`. MMC requests enter `sdmmc_request`, optionally DMA-map through `sd_pre_dma_transfer`, then run asynchronously in `sd_request`.

`sd_request` rejects missing/ejected cards, locks the parent controller, selects SD card share mode, switches clock to the cached `ios` values, and dispatches request classes: command-only requests use `sd_send_cmd_get_rsp`; block or SDIO extended block requests use DMA; other data requests use a temporary single-block buffer. It sets `bytes_xfered`, unlocks, and completes through `mmc_request_done`.

`sdmmc_set_ios` serializes power, width, timing, spread-spectrum depth, initial low-clock mode, and actual clock programming. Voltage switching stops forced clock toggling before selecting 1.8 V. Tuning programs TX phase based on timing and scans RX phase for SDR50/SDR104, while DDR50 uses fixed platform phase macros from the parent controller.

## Dependencies
The driver depends on the Realtek PCI core API and register definitions from `<linux/rtsx_pci.h>`, including command batching, DMA mapping/transfer, card power, pull control, voltage switching, clock switching, and slot callbacks. It depends on the MMC core for host registration, request lifecycle, tuning opcodes, card-detect/write-protect abstractions, and SD Express hooks. It also uses Linux workqueues, mutexes, runtime PM, PCI config access, scatter-gather helpers, and unaligned big-endian response accessors.

## Integration Points
- Platform binding is via `DRV_NAME_RTSX_PCI_SDMMC`, with `rtsx_pci_sdmmc_drv_probe` expecting a `struct pcr_handle` from the parent PCI reader driver.
- `pcr->slots[RTSX_SD_CARD]` is populated with the platform device and `rtsx_pci_sdmmc_card_event`, allowing the parent card reader to notify MMC of insertion/removal.
- MMC integration is through `devm_mmc_alloc_host`, `mmc_add_host`, `mmc_detect_change`, and `mmc_remove_host`.
- SD Express integration uses `.init_sd_express` to program Realtek firmware/PCIe relink state, disable SD interrupts, and mark the SD host ejected after switching to PCIe/NVMe mode.

## Risks
- Request completion is asynchronous; removal during transfer relies on `host_mutex`, `cancel_work_sync`, `rtsx_pci_complete_unfinished_transfer`, and careful `mrq` clearing to avoid double completion.
- DMA cookie reuse can go wrong if `data->host_cookie` does not match `host->cookie`; the code resets stale cookies but bad sequencing would corrupt mapping ownership.
- Response parsing depends on Realtek controller-specific status byte positions and special R2 CRC/end-bit reconstruction.
- SD Express transition disables SD interrupt handling and marks the host ejected; partial programming or incorrect PID-specific paths could strand the device.
- Tuning chooses the largest intersected phase window across multiple scans; marginal hardware may fail if the phase map is sparse or unstable.

## Test and Build Signals
- Build coverage comes from compiling the Realtek PCI SD/MMC host module with the parent Realtek PCI card reader support and MMC core enabled.
- Runtime smoke signals include successful `mmc_add_host`, card-detect callbacks, command-only requests, single-block PIO-like transfers, multi-block DMA reads/writes, voltage switching to 1.8 V, SDR50/SDR104 tuning, and clean removal during active I/O.
- Useful negative-path tests are card removal while `host->mrq` is active, stale pre-req DMA cookies, write-protect handling, and SD Express-capable PID 5261/5264 cards.
