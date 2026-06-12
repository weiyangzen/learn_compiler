# Research: sources/linux/drivers/dma/loongson/Kconfig

## Purpose
This `Kconfig` file defines the build-time menu entries for three Loongson DMA controller drivers: Loongson1 APB DMA, Loongson2 APB DMA, and Loongson2 chain multi-channel DMA.

## Important APIs/Data Structures
- `config LOONGSON1_APB_DMA`
- `config LOONGSON2_APB_DMA`
- `config LOONGSON2_APB_CMC_DMA`
- All three select `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`.
- Platform gating is done with `MACH_LOONGSON32`, `MACH_LOONGSON64`, and `COMPILE_TEST`.

## Control Flow
- The enclosing `if MACH_LOONGSON32 || MACH_LOONGSON64 || COMPILE_TEST` scopes visibility for all three options.
- Each symbol independently enables its corresponding object in `loongson/Makefile`.
- The help text documents important capability differences: Loongson2 APB DMA is single-channel and not mem-to-mem, while the CMC variant is multi-channel and bidirectional.

## Dependencies
- Build-time dependency on generic DMAengine and virtual-channel infrastructure.
- Architecture dependencies distinguish 32-bit Loongson1 from 64-bit Loongson2 drivers, while `COMPILE_TEST` permits off-target build validation.

## Integration Points
- Consumed directly by `loongson/Makefile`.
- Provides the user-facing configuration contract for the three runtime implementations in this directory.

## Risks
- The menu structure is simple, but capability descriptions matter because the drivers have materially different transfer models.
- If future SoCs share code or constraints, this file may need finer-grained dependencies than the current platform-wide gates.

## Test/Build Signals
- The direct signal is whether each symbol causes the expected source file to be compiled.
- `COMPILE_TEST` is the main build-coverage mechanism exposed here.
