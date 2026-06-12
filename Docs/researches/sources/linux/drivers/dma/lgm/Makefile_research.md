# Research: sources/linux/drivers/dma/lgm/Makefile

## Purpose
This `Makefile` connects the `INTEL_LDMA` Kconfig symbol to the Lightning Mountain DMA driver object.

## Important APIs/Data Structures
- `obj-$(CONFIG_INTEL_LDMA) += lgm-dma.o` is the only build rule in the file.

## Control Flow
- If `CONFIG_INTEL_LDMA=y` or `m`, Kbuild compiles and links `lgm-dma.o` into the kernel or module build as appropriate.
- If the symbol is disabled, this directory contributes no driver object.

## Dependencies
- Depends entirely on the symbol definition in `lgm/Kconfig`.
- Indirectly depends on the source file `lgm-dma.c` and its own internal compile dependencies.

## Integration Points
- Acts as the build bridge between menu configuration and the runtime implementation.
- Keeps the LGM DMA driver isolated to a single object, which simplifies symbol scoping and build ownership.

## Risks
- There is no granular split of the driver into multiple objects, so any compile issue in `lgm-dma.c` breaks the entire feature.
- The file itself is low risk; its correctness is mostly whether the symbol/object mapping stays accurate.

## Test/Build Signals
- The only direct signal is whether enabling `CONFIG_INTEL_LDMA` causes `lgm-dma.o` to appear in the build.
- No runtime or test logic exists here.
