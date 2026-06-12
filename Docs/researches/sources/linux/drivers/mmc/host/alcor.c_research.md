# Research: sources/linux/drivers/mmc/host/alcor.c

## Purpose

`alcor.c` implements the MMC/SD platform child driver for Alcor Micro AU6601/AU6621 PCI card-reader controllers. It exposes one `mmc_host` backed by the Alcor PCI core register helpers and handles command issue, response collection, card-detect/write-protect status, PIO transfer, limited single-page-at-a-time DMA, power sequencing, signal voltage switching, interrupts, timeout recovery, suspend, and resume. The source explicitly notes that much of the hardware programming was reverse engineered, so conservative sequencing and reset behavior are part of the driver contract.

## Important APIs and Data Structures

- `struct alcor_sdmmc_host` is the private MMC host state: current `mmc_request`, `mmc_command`, `mmc_data`, DMA/PIO scatterlist state, delayed timeout work, command mutex, cached IRQ status, Alcor PCI private pointer, and current power mode.
- `enum alcor_cookie` marks MMC data as unmapped, pre-mapped, or DMA-mapped through `data->host_cookie`.
- `struct alcor_pll_conf` and `alcor_pll_cfg[]` describe available controller clock sources and divider limits.
- `alcor_sdc_ops` wires the MMC core entry points: `.request`, `.pre_req`, `.post_req`, `.set_ios`, `.get_cd`, `.get_ro`, `.card_busy`, and `.start_signal_voltage_switch`.
- Register access goes through `alcor_read8/16/32`, `alcor_write8/16/32`, and big-endian command/response helpers from the Alcor PCI support layer, not direct raw MMIO.
- `devm_mmc_alloc_host`, `devm_request_threaded_irq`, `mmc_add_host`, and `mmc_request_done` are the main kernel/MMC integration APIs.

## Control Flow

Probe allocates the `mmc_host`, stores the Alcor PCI platform data, masks interrupts, registers a shared threaded IRQ, initializes the mutex and timeout work, configures MMC capabilities, performs low-level hardware init, and calls `mmc_add_host`. `alcor_request()` serializes through `cmd_mutex`, stores the active request, checks card presence, and starts the command or completes with `-ENOMEDIUM`.

Command setup happens in `alcor_send_cmd()`: it prepares associated data, writes opcode/argument, encodes the response type, arms the software timeout, and starts command transfer. The top-half IRQ acknowledges status and handles the fast path for simple command/data-done events; complex or error conditions mask SD interrupts and wake `alcor_irq_thread()`. Data flow branches between PIO and DMA: PIO uses `sg_mapping_iter` and transfers one block through the controller buffer; DMA maps only qualifying CMD18/CMD25-style multi-block requests and programs one 4 KiB segment per DMA-done interrupt.

Completion is staged through `alcor_finish_data()` and `alcor_request_complete()`. Multi-block transfers may issue the stop command after data, especially on errors or open-ended requests. Timeout work resets command/data engines, sets `-ETIMEDOUT`, and completes the request without cancelling itself again.

## Dependencies

- Linux MMC core: `struct mmc_host`, `struct mmc_request`, host ops, capabilities, command/data flags, and request completion.
- Alcor PCI support: `linux/alcor_pci.h`, register constants such as `AU6601_*`, `struct alcor_pci_priv`, and `struct alcor_dev_cfg`.
- DMA mapping and scatterlist iteration for optional DMA and PIO buffer traversal.
- Workqueue, mutex, interrupt, PCI/platform, PM, and delay APIs.

## Integration Points

- Platform driver name and ID are `DRV_NAME_ALCOR_PCI_SDMMC`, supplied by the parent Alcor PCI driver through `pdev->dev.platform_data`.
- The IRQ is shared with the parent/other functions and split into top-half and threaded handling.
- Card-detect and over-current events are surfaced to MMC through `mmc_detect_change()` and warning logs.
- MMC pre/post request hooks map and unmap DMA scatterlists, using `data->host_cookie` as the state handoff.
- Sleep PM calls `alcor_hw_uninit()` on suspend and `alcor_hw_init()` on resume.

## Risks

- Hardware behavior is reverse engineered; power-on and hardware-init ordering have comments warning that timing changes may break the internal controller state machine.
- DMA only supports 4 KiB aligned/length scatterlist segments and is restricted to multi-block read/write opcodes; unsupported shapes silently fall back to PIO.
- IRQ masking can miss status updates, as noted by the source, so threaded error handling depends on captured `irq_status_sd`.
- Timeout and removal paths must coordinate with `cmd_mutex` and delayed work to avoid double completion.
- `mmc->max_req_size` uses `mmc->max_blk_size`, which is not locally assigned before the calculation and therefore relies on MMC core defaults.

## Test and Build Signals

- Build coverage requires the Alcor PCI support header/constants and the platform child device from the parent card-reader driver.
- Useful runtime signals are `dev_dbg()` command/data traces, timeout logs, over-current warnings, and card insertion/removal detection.
- Exercise paths should include no-card requests, single-block PIO read/write, qualifying 4 KiB-segment multi-block DMA, CMD12-after-error, UHS voltage switching, suspend/resume, and request timeout recovery.
- Static checks should pay attention to `data->host_cookie`, DMA map/unmap pairing, and request completion under IRQ, timeout, remove, and card-removal paths.
