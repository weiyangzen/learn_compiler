# Research: sources/linux/drivers/mmc/host/mmci_stm32_sdmmc.c

## Purpose

This file supplies STM32 SDMMC-specific operations for the generic MMCI driver. It replaces generic DMA with STM32 internal DMA, adds linked-list and bounce-buffer handling, programs STM32 clock/power quirks, implements busy completion and voltage-switch sequencing, and supports delay-block tuning for high-speed modes.

## Important APIs/Data Structures

- `struct sdmmc_idma` stores STM32 internal DMA state: mapped SG descriptor memory, optional bounce buffer, DMA addresses, and whether a bounce buffer is needed.
- `struct sdmmc_lli_desc` describes STM32 IDMA linked-list entries containing link address, memory base, and transfer size.
- `struct sdmmc_dlyb`, `struct sdmmc_tuning_ops`, `dlyb_tuning_mp15_ops`, and `dlyb_tuning_mp25_ops` model STM32 delay-block variants and their enable, input-clock, preparation, and phase-setting callbacks.
- `sdmmc_variant_ops` is the `mmci_host_ops` table installed by `sdmmc_variant_init()`, overriding data validation/preparation, IDMA start/finalize/error, data-control generation, clock/power programming, busy completion, and voltage-switch hooks.
- Delay-block and SYSCFG register definitions cover both MP15-style `DLYB_*` and MP25-style `DLYBSD_*` tuning hardware.

## Control Flow

- `sdmmc_variant_init()` is called from the STM32 SDMMC `variant_data` in `mmci.c`. It installs `sdmmc_variant_ops`, caches the current power register, maps an optional second DT resource for delay-block registers, chooses MP15 or MP25 tuning ops, stores it in `host->variant_priv`, and exposes `execute_tuning` through `host->mmc_ops`.
- Data validation in `sdmmc_idma_validate_data()` checks SG offset and length alignment. If the SG list is not suitable for IDMA, it allocates a coherent bounce buffer sized to `host->mmc->max_req_size` and marks `use_bounce_buffer`.
- Data preparation maps SG entries for DMA or copies write data into the bounce buffer. Completion unmaps SG or copies read data back out of the bounce buffer.
- `sdmmc_idma_start()` programs either a single IDMA base address or an IDMA linked list. Linked-list mode fills descriptors, marks the final descriptor by clearing `MMCI_STM32_ULA`, writes list/base/size registers, and enables IDMA plus LLI mode.
- `mmci_sdmmc_set_clkreg()` computes STM32 SDMMC dividers, bus-width bits, DDR and high-speed bits, hardware flow control, and any DT-added clock bits before calling the shared `mmci_write_clkreg()`.
- `mmci_sdmmc_set_pwrreg()` handles reset-based power-off, STM32 power-cycle state, IRQ mask restoration after reset, and voltage-switch bit preservation.
- `sdmmc_execute_tuning()` enables the delay block for SDR104/HS200 above 50 MHz, selects feedback clock, prepares delay units, scans phases using `mmc_send_tuning()`, and programs the midpoint of the longest passing window.
- Voltage switching uses `sdmmc_pre_sig_volt_vswitch()` to arm the switch and `sdmmc_post_sig_volt_switch()` to set the switch bit, poll `MCI_STM32_VSWEND`, clear completion flags, and drop switch bits.

## Dependencies

- Depends on `mmci.h` for shared host state, register offsets, data-control bits, and write helpers.
- Uses DMA mapping and coherent DMA allocation for IDMA descriptors and bounce buffers.
- Uses Device Tree resource mapping through `devm_of_iomap()` and compatibility checks for MP25 delay-block behavior.
- Uses reset controls, I/O polling helpers, scatterlist copy helpers, barriers, and the MMC tuning/voltage APIs.

## Integration Points

- The generic MMCI probe and request/IRQ code remain in `mmci.c`; this file plugs into that flow only via `mmci_host_ops` and `host->mmc_ops->execute_tuning`.
- STM32 SDMMC variants in `mmci.c` select this file by setting `.init = sdmmc_variant_init` and IDMA/LLI sizing fields such as `stm32_idmabsize_mask` and `stm32_idmabsize_align`.
- Delay-block support requires an optional second MMIO resource in the same DT node; without it, tuning support is simply not installed.
- Voltage switching and power sequencing integrate with generic `mmci_sig_volt_switch()` and `mmci_set_ios()` through pre/post and set-power hooks.

## Risks

- IDMA alignment rules are strict and differ for the last SG element. Incorrect validation can cause hardware DMA faults or corrupted transfers.
- Bounce-buffer handling must preserve write-before-DMA and read-after-DMA ordering; missing barriers or copyback would corrupt data.
- Linked-list descriptors are hardware-visible coherent memory. Descriptor address/size fields and final-link markers must match the STM32 revision-specific limits.
- Power-off asserts and deasserts reset, which loses IRQ masks; failure to restore masks breaks later interrupts.
- Tuning scans rely on `mmc_send_tuning()` stability and longest-window selection. Bad delay-block mapping or phase programming can make high-speed modes fail intermittently.

## Test/Build Signals

- Build coverage requires `CONFIG_MMC_STM32_SDMMC` alongside the MMCI core.
- Probe should succeed both with and without a delay-block resource; with delay block present, high-speed tuning should expose `execute_tuning`.
- Data-path testing should include aligned SG IDMA, unaligned bounce-buffer transfers, single-segment IDMA, linked-list IDMA, read and write directions, and error paths.
- High-speed validation should cover SDR104, HS200, DDR modes, voltage switch to 1.8 V, R1B busy completion, and runtime power-cycle behavior.
