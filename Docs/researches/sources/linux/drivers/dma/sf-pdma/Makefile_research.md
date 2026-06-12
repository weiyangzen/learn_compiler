# Research: sources/linux/drivers/dma/sf-pdma/Makefile

## Purpose
This Makefile connects the `SF_PDMA` Kconfig symbol to the actual SiFive PDMA object file. It is the build-system entry that causes the driver implementation to be compiled and linked.

## Important APIs/Data Structures
- `obj-$(CONFIG_SF_PDMA) += sf-pdma.o` is the only build rule in this file.
- The rule produces a single translation unit from `sf-pdma.c`.

## Control Flow
- If `CONFIG_SF_PDMA=y`, `sf-pdma.o` is linked into the kernel image.
- If `CONFIG_SF_PDMA=m`, `sf-pdma.o` is built into a loadable module.
- If the symbol is unset, this directory contributes no object code.

## Dependencies
- Depends on `CONFIG_SF_PDMA` being defined by the companion Kconfig file.
- Indirectly depends on the source and header files in this directory to compile successfully.

## Integration Points
- Serves as the bridge between Kconfig policy and the DMA driver source file.
- Keeps the SiFive PDMA driver isolated as one object, which simplifies module packaging and link-time inclusion.

## Risks
- Minimal risk in the file itself; the main failure mode is stale object naming if the source file or config symbol changes without updating this rule.

## Test/Build Signals
- Build signal: `make V=1` should show `sf-pdma.o` compiled only when `CONFIG_SF_PDMA` is enabled.
- Packaging signal: module or built-in status follows the value of `CONFIG_SF_PDMA`.

