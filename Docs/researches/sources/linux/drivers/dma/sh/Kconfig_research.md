# Research: sources/linux/drivers/dma/sh/Kconfig

## Purpose
This Kconfig file defines the DMA-engine configuration symbols for the SuperH and Renesas DMA driver family. It separates common helper support from individual controller drivers and establishes the dependency graph for that subsystem slice.

## Important APIs/Data Structures
- `config RENESAS_DMA` is a hidden helper symbol that selects the generic DMAengine core.
- `config SH_DMAE_BASE` is the common helper layer for Renesas SuperH DMA controllers and is the prerequisite for `SH_DMAE`.
- `config SH_DMAE`, `RCAR_DMAC`, `RENESAS_USB_DMAC`, and `RZ_DMAC` are the user-visible controller selections.
- Several symbols `select DMA_VIRTUAL_CHANNELS`, reflecting which controller implementations depend on `virt-dma`.

## Control Flow
- Enabling `SH_DMAE_BASE` provides the shared helper implementation compiled by the Makefile as `shdma-base.o`.
- `SH_DMAE` builds the classic SuperH DMAC on top of that base helper.
- `RCAR_DMAC`, `RENESAS_USB_DMAC`, and `RZ_DMAC` enable separate controller drivers with their own source files.
- At configuration time, dependency expressions constrain when these symbols appear and what framework symbols they pull in.

## Dependencies
- `SH_DMAE_BASE` depends on `SUPERH || COMPILE_TEST`, `!SUPERH || SH_DMA`, and `!SH_DMA_API`, and defaults on when the legacy SuperH DMA environment is present.
- The Renesas controller drivers depend on `ARCH_RENESAS || COMPILE_TEST`.
- The file depends on the generic Kconfig engine and the DMAengine symbols selected here.

## Integration Points
- Drives the object selection logic in `drivers/dma/sh/Makefile`.
- Encodes which controller families require only the generic DMAengine core versus both DMAengine and virtual-channel support.
- Separates a reusable helper layer (`SH_DMAE_BASE`) from controller-specific drivers, which mirrors the source tree layout.

## Risks
- Hidden helper symbols and `select` chains make configuration behavior less obvious to users reading only menu prompts.
- `COMPILE_TEST` exposure can allow configurations that build successfully without corresponding runtime-capable hardware.
- Dependency interaction with legacy SuperH DMA symbols (`SH_DMA`, `SH_DMA_API`) is subtle and can hide or expose options unexpectedly.

## Test/Build Signals
- Build signal: toggling these symbols changes which objects the companion Makefile compiles.
- Configuration signal: `menuconfig` should show separate entries for the common SuperH helper and the individual Renesas controller drivers when dependencies are met.

