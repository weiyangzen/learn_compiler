# Research: sources/linux/drivers/dma/stm32/Kconfig

## Purpose
This Kconfig file declares the selectable STM32 DMA-related drivers in this subtree and defines their build-time dependency relationships.

## Important APIs/Data Structures
- `config STM32_DMA` enables the classic STM32 DMA controller and selects `DMA_ENGINE` plus `DMA_VIRTUAL_CHANNELS`.
- `config STM32_DMAMUX` enables the STM32 DMA multiplexer and depends on `STM32_DMA`.
- `config STM32_MDMA` enables the STM32 master DMA controller and depends on OF while selecting the DMAEngine core pieces.
- `config STM32_DMA3` enables the newer STM32 DMA3 driver as a tristate and selects the same core DMAEngine infrastructure.

## Control Flow
This file is declarative rather than executable:
1. If `ARCH_STM32` or `COMPILE_TEST` is set, the menu becomes visible.
2. Individual config symbols gate compilation in the matching `Makefile`.
3. Those object selections determine whether the corresponding platform drivers are linked and available for probe.

## Dependencies
- Depends on the Kconfig environment for `ARCH_STM32`, `COMPILE_TEST`, `OF`, `DMA_ENGINE`, and `DMA_VIRTUAL_CHANNELS`.
- Ties directly to `sources/linux/drivers/dma/stm32/Makefile`.

## Integration Points
- `STM32_DMA` controls `stm32-dma.o`.
- `STM32_DMAMUX` controls `stm32-dmamux.o`.
- `STM32_MDMA` controls `stm32-mdma.o` from the same directory, even though that source is outside this work item.
- `STM32_DMA3` controls `stm32-dma3.o`.

## Risks
- `STM32_DMAMUX` depends specifically on `STM32_DMA`, so the DMAMUX router cannot be built alongside DMA3 alone through this Kconfig file.
- `STM32_DMA3` is tristate while `STM32_DMA` and `STM32_DMAMUX` are bools, so module-vs-built-in behavior differs across the STM32 DMA drivers.

## Test/Build Signals
- The primary signal is build-time visibility and successful object selection through Kconfig.
- `COMPILE_TEST` support indicates these drivers are intended to remain buildable even off STM32 hardware.
