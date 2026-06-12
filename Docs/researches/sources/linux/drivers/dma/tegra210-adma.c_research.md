# Research: sources/linux/drivers/dma/tegra210-adma.c

## Purpose
This file implements the Tegra ADMA controller used on Tegra210, Tegra186, and Tegra264 class SoCs. It provides a DMAengine cyclic slave interface, mainly for AHUB-style audio DMA paths, with SoC-specific register layouts and request routing rules.

## Important APIs/Data Structures
- `struct tegra_adma_chip_data`: describes register offsets, field widths, page programming hooks, request limits, FIFO sizing, and channel counts for each SoC family.
- `struct tegra_adma_chan_regs`: cached programming image for one channel.
- `struct tegra_adma_desc`: `virt_dma_desc` plus buffer/period metadata and programmed channel registers.
- `struct tegra_adma_chan`: virtual DMA channel state, reserved request tracking, active descriptor, transfer position accounting, and optional global FIFO/config offsets.
- `struct tegra_adma`: controller object holding DMAengine device, register bases, reserved request bitmaps, PM state, and per-channel array.
- DMAengine hooks: `tegra_adma_slave_config`, `tegra_adma_prep_dma_cyclic`, `tegra_adma_issue_pending`, `tegra_adma_tx_status`, `tegra_adma_pause`, `tegra_adma_resume`, `tegra_adma_terminate_all`, `tegra_adma_synchronize`.
- Virtual DMA helpers: `vchan_init`, `vchan_tx_prep`, `vchan_issue_pending`, `vchan_cyclic_callback`, `vchan_find_desc`.

## Control Flow
- Probe matches chip data, resolves either legacy single-range or newer page/global register mappings, reads optional `dma-channel-mask`, initializes each usable channel with IRQ and `virt-dma`, powers the block, initializes hardware, and registers DMAengine plus OF translation.
- Descriptor prep validates buffer alignment and period geometry, allocates a `tegra_adma_desc`, fills `ch_regs` through `tegra_adma_set_xfer_params`, and queues it through virt-dma.
- `tegra_adma_set_xfer_params` derives request selector bits, direction, FIFO sizing, burst encoding, global config, and transfer count from `dma_slave_config` and the OF-selected request index.
- `issue_pending` starts the next virt-dma descriptor if the channel is idle.
- Start writes transfer count, control, source/target addresses, per-channel or global FIFO/config registers, then asserts the command bit and records the active descriptor.
- ISR clears transfer-done status and emits `vchan_cyclic_callback` for the active cyclic descriptor.
- Pause/resume toggle the controller pause bit and poll for the paused state; terminate stops hardware, frees the reserved request line, drains queued descriptors, and clears active state.
- Runtime suspend snapshots active channel registers and global command state; runtime resume reapplies them and reprograms global page selection where required.

## Dependencies
- Linux `virt-dma` framework for queueing and callback dispatch.
- Runtime PM and the `d_audio` AHUB clock.
- Device tree for register layout, per-channel IRQs, channel mask, and request selection through OF DMA translation.
- Polling helpers from `linux/iopoll.h`.

## Integration Points
- Exposes `DMA_SLAVE`, `DMA_PRIVATE`, and `DMA_CYCLIC`; unlike the APB DMA driver, this implementation only prepares cyclic transfers.
- OF DMA clients supply one argument interpreted as the ADMA request index; request `0` is explicitly rejected.
- Request reservation uses controller-global TX/RX bitmaps so two channels cannot claim the same ADMAIF request concurrently.
- SoC-specific page configuration hooks (`tegra186_adma_global_page_config`, `tegra264_adma_global_page_config`) integrate the driver with multi-page controller address spaces.

## Risks
- The pause/resume functions dereference `tdc->desc`; calling them on an idle channel would be unsafe if upper layers violate expectations.
- Request ownership is direction-sensitive; reusing a reserved request with the opposite direction returns `-EINVAL`.
- Residue reporting is segment-oriented and based on buffer counter wrap tracking, which is good for cyclic audio but not a generic byte-precise model.
- Channel availability depends on `dma-channel-mask`; partial or incorrect masks can silently remove channels from service.
- Newer SoC support depends heavily on correct register-offset metadata in `chip_data`; mistakes there would misprogram global vs per-channel registers.

## Test/Build Signals
- Build-time signals: OF match table for three Tegra generations and `module_platform_driver` registration.
- Runtime success indicators: probe log with registered channel count, successful PM bring-up, and OF DMA controller registration.
- Runtime failure indicators: invalid request index logs, IRQ allocation failures, stop/pause timeout messages, and PM clock-enable errors.

