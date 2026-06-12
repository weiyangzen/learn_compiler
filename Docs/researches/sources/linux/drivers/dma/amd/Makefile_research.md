# Research: sources/linux/drivers/dma/amd/Makefile

## Purpose
This AMD DMA `Makefile` is the subdirectory-level build dispatcher. It maps the three AMD DMA config symbols to their child directories.

## Important APIs/Data Structures
- `obj-$(CONFIG_AMD_AE4DMA) += ae4dma/`
- `obj-$(CONFIG_AMD_PTDMA) += ptdma/`
- `obj-$(CONFIG_AMD_QDMA) += qdma/`

## Control Flow
- Kbuild descends only into the subdirectories whose `CONFIG_*` symbol is enabled.
- Each child directory then defines its own composite objects and PCI-specific pieces.

## Dependencies
- The symbols come from `drivers/dma/amd/Kconfig`.
- Child directory makefiles must expose the final objects.

## Integration Points
- This is the narrow bridge between the generic DMA subtree makefile and AMD-specific driver sources.
- It explains why the AE4, PTDMA, and QDMA sources are physically isolated into separate subdirectories.

## Risks
- Minimal logic here, but incorrect directory names or symbol mismatches would make whole AMD driver families disappear from the build.

## Test/Build Signals
- Build output should show descent into `ae4dma/`, `ptdma/`, or `qdma/` only when the corresponding configs are enabled.
