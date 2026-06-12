# Research: sources/linux/drivers/mmc/host/mmci.c

## Purpose

This file implements the generic ARM PrimeCell PL180/PL181 MMCI host driver and its built-in ARM, ST, STM32, Ux500, and Qualcomm variant table. It connects the MMC core to AMBA-discovered MMCI controllers, manages command and data-path state machines, PIO and DMA transfers, busy detection, SDIO IRQs, voltage switching, runtime PM, and controller registration.

## Important APIs/Data Structures

- `variant_data` instances such as `variant_arm`, `variant_ux500v2`, `variant_stm32_sdmmcv3`, and `variant_qcom` describe register bit encodings, FIFO sizes, DMA quirks, clock algorithms, busy handling, and optional variant init callbacks.
- `struct mmci_host` is the per-controller runtime state from `mmci.h`; this file owns request pointers, cached clock/power/data registers, DMA state, SG PIO iterator, IRQ masks, busy state, and PM state.
- `mmci_ops` exposes the MMC host operations: `.request`, `.pre_req`, `.post_req`, `.set_ios`, `.get_ro`, `.get_cd`, and `.start_signal_voltage_switch`, with SDIO and busy callbacks added conditionally during probe.
- The generic variant operation table `mmci_variant_ops` delegates DMA-engine support through `mmci_dmae_*` helpers when `CONFIG_DMA_ENGINE` is enabled, otherwise it provides only data-control setup.
- AMBA integration is through `mmci_ids`, `mmci_driver`, `mmci_probe()`, and `mmci_remove()`.

## Control Flow

- Probe validates platform data or DT, allocates `mmc_host`, parses DT/MMC properties, acquires pinctrl, clock, reset, regulators, maps registers, initializes the selected variant, sets MMC caps and size limits, requests command/data IRQs, initializes DMA, enables runtime PM, and calls `mmc_add_host()`.
- A request enters `mmci_request()`. Data is optionally recovered from a prepared DMA cookie, read/datactrl-first transfers are started before the command, optional SBC is issued first, and the final command is written via `mmci_start_command()`.
- `mmci_start_command()` builds the CPSM command word from response type, stop opcode, data-command requirement, busy timeout, and voltage-switch hooks before programming `MMCIARGUMENT` and `MMCICOMMAND`.
- `mmci_start_data()` computes the timeout and data length, builds `MMCIDATACTRL`, chooses DMA through `mmci_dma_start()` when possible, otherwise initializes SG PIO and enables FIFO interrupts through `mmci_set_mask1()`.
- IRQ processing starts in `mmci_irq()`, masks and clears status, optionally services single-IRQ PIO, then runs command and data completion in variant-selected order. `mmci_cmd_irq()` records responses and advances SBC/data sequencing; `mmci_data_irq()` handles errors, DMA finalization, stop command dispatch, and `mmc_request_done()`.
- PIO transfer is handled by `mmci_pio_irq()`, `mmci_pio_read()`, and `mmci_pio_write()` using `sg_mapping_iter`; DMA uses DMA-engine descriptors in `mmci_dmae_prep_data()`, `mmci_dmae_start()`, `mmci_dmae_finalize()`, and error/unmap helpers.
- Runtime suspend/resume saves or restores MMCI registers for variants that gate power through `MMCIPOWER`, disables/enables the clock, and restores pinctrl state.

## Dependencies

- Kernel subsystems: AMBA bus, MMC core, DMA engine, clocks, reset controller, regulators, GPIO descriptors, pinctrl, runtime PM, scatterlist mapping, timers/workqueues, and IRQ handling.
- Local register and type definitions come from `mmci.h`.
- Optional variant glue is supplied by `mmci_qcom_dml.c` through `qcom_variant_init()` and by `mmci_stm32_sdmmc.c` through `sdmmc_variant_init()`.
- Device Tree parsing depends on generic `mmc_of_parse()` plus ST-specific properties such as `st,sig-dir-*`, `st,neg-edge`, and `st,use-ckin`.

## Integration Points

- The MMC core calls the `mmc_host_ops` request, power, card-detect, voltage-switch, SDIO IRQ, and busy callbacks.
- AMBA ID matching selects the variant data; each variant can override the generic `mmci_host_ops` to alter clock programming, data-control layout, DMA, busy completion, and voltage switching.
- DMA pre/post request integration uses `data->host_cookie` and `host->next_cookie` to prepare a following request before it is issued.
- GPIO/pinctrl integration covers card detect, write protect, open-drain pin state, and ST level-translator probing.
- Runtime PM autosuspend is enabled after host registration and interacts with SDIO IRQ enablement to keep the controller powered while card IRQs are armed.

## Risks

- The file has many variant-dependent register encodings. A bit that is correct for PL180 may be wrong for STM32 SDMMC or Qualcomm SDCC, so changes must respect `variant_data` flags.
- Request completion crosses interrupt, DMA, and busy-detect state machines. Incorrect ordering can double-complete a request, leave `host->data` set, or miss a busy-end IRQ.
- DMA fallback is subtle: descriptor preparation, SG unmapping, `host_cookie`, and PIO fallback must stay consistent on both normal and error paths.
- Busy timeout handling can wake the threaded IRQ path, reset hardware, and finish the request; any changes around R1B commands need to account for that reset path.
- `mmci_ops` is a static structure that is patched at probe for busy and SDIO support, so cross-variant assumptions can leak if multiple instances with different capabilities coexist.

## Test/Build Signals

- Build coverage requires `CONFIG_MMC_ARMMMCI`; additional paths compile with `CONFIG_DMA_ENGINE`, `CONFIG_MMC_QCOM_DML`, and `CONFIG_MMC_STM32_SDMMC`.
- Probe logs identify AMBA part, designer, revision, IRQs, and DMA channels; these are useful first signals that variant selection and resources are correct.
- Functional signals include successful command-only requests, read/write DMA, PIO fallback for small or unsupported transfers, CMD23/SBC paths, R1B busy commands, card detect/write protect, and SDIO IRQ delivery.
- PM validation should cover autosuspend/resume plus SDIO IRQ wake behavior, because register save/restore and IRQ rearming are variant-sensitive.
