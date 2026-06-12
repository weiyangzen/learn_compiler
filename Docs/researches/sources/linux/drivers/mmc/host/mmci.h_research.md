# Research: sources/linux/drivers/mmc/host/mmci.h

## Purpose

This header defines the shared register map, bit fields, variant descriptors, host operations, per-host state, and cross-file entry points for the ARM PrimeCell MMCI driver family. It is the contract between the generic `mmci.c` core and optional Qualcomm DML and STM32 SDMMC variant implementations.

## Important APIs/Data Structures

- Register offsets such as `MMCIPOWER`, `MMCICLOCK`, `MMCICOMMAND`, `MMCIDATACTRL`, `MMCISTATUS`, `MMCIMASK0`, `MMCIFIFO`, and STM32 IDMA registers describe the MMCI hardware programming surface.
- Bit definitions cover generic PL180 fields plus ST, Ux500, Qualcomm, and STM32-specific command, clock, data, status, interrupt, clear, power, and DMA fields.
- `enum mmci_busy_state` models Ux500-style DAT0 busy-detect interrupt sequencing with start IRQ, end IRQ, and done states.
- `struct variant_data` is the core variant contract. It captures register encodings, FIFO geometry, data length/block-size limits, DMA restrictions, clock algorithms, busy detection, SDIO IRQ support, power quirks, and the variant `init()` callback.
- `struct mmci_host_ops` defines variant hooks for validation, DMA preparation/finalization, data-control creation, clock/power programming, busy completion, and voltage-switch phases.
- `struct mmci_host` stores mapped registers, current request/command/data, cached register values, locks, clocks, reset, pinctrl, DMA state, SG PIO state, variant-private data, and timeout work.

## Control Flow

- `mmci.c` chooses a `variant_data` entry from its AMBA ID table, stores it in `host->variant`, and calls `variant->init(host)`.
- The variant init callback assigns `host->ops` to a `mmci_host_ops` table, either the generic DMA-engine table or a specialized table from the Qualcomm/STM32 helper files.
- Core request code uses `host->ops` to validate data, prepare DMA, compute `MMCIDATACTRL`, start DMA, complete DMA, program clock/power, and handle busy or voltage-switch callbacks.
- Register bit definitions are used directly by all three MMCI-related C files to construct register values and interpret interrupt status.

## Dependencies

- The header depends on kernel declarations for clocks, DMA channels, MMC requests/commands/data/hosts, scatterlist iteration, timers, delayed work, pinctrl, reset controls, and platform data through included C files.
- `CONFIG_DMA_ENGINE` gates prototypes for generic DMA-engine helpers implemented in `mmci.c`.
- `CONFIG_MMC_QCOM_DML` and `CONFIG_MMC_STM32_SDMMC` gate external variant init prototypes, providing no-op inline fallbacks when those files are not built.

## Integration Points

- `mmci.c` includes this header for all register constants and shared structs.
- `mmci_qcom_dml.c` uses `mmci_host`, generic `mmci_dmae_*` helpers, and Qualcomm-specific register bits to install a DML-aware variant operations table.
- `mmci_stm32_sdmmc.c` uses STM32 SDMMC/IDMA register definitions, shared write helpers, and the variant hook interface to override DMA, tuning, clock, power, busy, and voltage-switch behavior.
- The MMC core indirectly depends on this header through the host operation implementation and the layout returned by `mmc_priv()`.

## Risks

- `struct variant_data` packs many bool and bitfield quirks. Adding or reusing a field without documenting which hardware consumes it can silently alter unrelated variants.
- Several macros have identical numeric bits with variant-specific meanings; using a generic bit in a STM32 or Qualcomm path can be wrong even if it compiles.
- `mmci_dctrl_blksz()` assumes a power-of-two block size via `ffs(host->data->blksz)`, so callers must validate data before use unless `datactrl_any_blocksz` is handled by a variant-specific callback.
- Conditional prototypes mean helper files can disappear at build time; callers must rely on the configured no-op init behavior and not assume variant-private hooks are present.

## Test/Build Signals

- Header correctness is mainly validated by building `mmci.c`, `mmci_qcom_dml.c`, and `mmci_stm32_sdmmc.c` under different config combinations.
- Compile errors around missing prototypes, struct fields, or register macros will surface quickly because all MMCI files include this header.
- Runtime signals are variant-specific: correct clock/data command encodings, DMA operation, SDIO IRQs, and busy completion indicate the shared definitions match the hardware variant.
