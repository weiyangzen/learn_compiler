# Research: sources/linux/drivers/mmc/host/wmt-sdmmc.c

## Purpose

`wmt-sdmmc.c` is a platform MMC/SD host driver for Wondermedia SDHC controllers, matched through device tree. It programs SDMMC registers, a simple descriptor-based DMA engine, regular and DMA IRQs, clock/power/card-detect behavior, and PM suspend/resume.

## Important APIs/Data Structures

- `struct wmt_dma_descriptor` is the hardware DMA descriptor: flags, data buffer address, branch address, and reserved word.
- `struct wmt_mci_caps` describes SoC-specific host limits and capabilities.
- `struct wmt_mci_priv` stores the MMC host, MMIO base, regular/DMA IRQs, coherent descriptor buffer, command/data completions, active request/command, SDMMC clock, device pointer, and polarity flags.
- `wmt_mci_ops` implements `.request`, `.set_ios`, `.get_ro`, and `.get_cd`.
- `wm8505_caps` and `wmt_mci_dt_ids` provide the device-tree capability match for `"wm,wm8505-sdhc"`.

## Control Flow

- Probe reads device-tree match data, parses two IRQs, allocates `mmc_host`, applies caps/limits, reads `sdon-inverted` and `cd-inverted`, maps registers, requests regular and DMA IRQs, allocates coherent descriptors, gets/enables the SDMMC clock, resets hardware, and calls `mmc_add_host()`.
- `wmt_mci_request()` records the active request/command, converts MMC response type encodings for the controller, and either sends a command-only request or configures DMA for data requests.
- Data setup maps SG entries, builds one DMA descriptor per block-sized chunk, marks the last descriptor, sets DMA direction, initializes command and DMA completions, starts DMA, and starts the command.
- The regular ISR handles card insertion, command/response done, response/data timeout, command-only completion, stop-command completion, and coordination with DMA completion.
- The DMA ISR checks the DMA completion event, sets data error on failures, disables DMA interrupts, completes the DMA completion, and finishes the request if command completion already occurred.
- `wmt_complete_data_request()` unmaps SG, computes bytes transferred, reads the response, completes single-block requests, or sends a stop command for multi-block requests.
- `set_ios()` resets and powers hardware on power-up, powers off on power-off, changes the clock rate, and sets 1/4/8-bit bus mode bits.
- Remove resets the controller, frees coherent descriptors and IRQs, removes the MMC host, unmaps registers, and releases the clock.

## Dependencies

- Kernel platform, OF/device-tree, IRQ, MMIO, DMA mapping/coherent allocation, clock, completion, MMC host, and PM APIs.
- Requires a device-tree node with compatible string, register resource, two IRQs, and a clock.
- Uses hardware DMA descriptors and expects SG DMA mappings to split into block-sized descriptor chunks within allocated descriptor capacity.

## Integration Points

- Registers through `module_platform_driver(wmt_mci_driver)`.
- Matches OF nodes via `MODULE_DEVICE_TABLE(of, wmt_mci_dt_ids)`.
- Exposes MMC host operations to the MMC core and completes requests with `mmc_request_done()`.
- Uses `mmc_detect_change()` in the regular ISR for card insertion status.
- PM hooks are wired with `DEFINE_SIMPLE_DEV_PM_OPS()`.

## Risks

- Command and DMA interrupt ordering is coordinated through completion pointers; stale pointers or double completion could finish the same request twice.
- Descriptor construction assumes block-sized chunks and enough coherent space for `mmc->max_blk_count * 16` bytes.
- Error handling sets data timeout for any non-success DMA event, losing finer-grained error detail.
- Suspend/resume only resets selected bits and re-enables clock/interrupt/card-detect state; active transfers during suspend would need higher-layer quiescing.
- Card-detect and power polarity depend on device-tree boolean properties.

## Test/Build Signals

- Build requires platform, OF, clock, DMA, PM sleep, and MMC host support.
- Device-tree validation should include compatible string, two interrupts, register map, clock, and polarity properties.
- Runtime tests should cover command-only requests, single- and multi-block reads/writes, stop-command completion, DMA error IRQs, card-detect inversion, write-protect reporting, clock changes, 1/4/8-bit bus selection, remove, and suspend/resume.
