# Research: sources/linux/drivers/media/pci/cobalt/m00235_fdma_packer_memmap_package.h

## Purpose
Defines the FPGA FDMA packer control register used to select captured video packing format.

## Important APIs/Data Structures
`struct m00235_fdma_packer_regmap` contains one `control` register. Bit macros cover enable, two-bit pack format selection, and endian-format selection.

## Control Flow
No executable flow exists. `cobalt_enable_input` writes this control register based on selected V4L2 pixel format.

## Dependencies
Depends on exact FPGA register layout and `uint32_t` type availability.

## Integration Points
Addressed through `COBALT_CVI_PACKER(cobalt, channel)`. It integrates V4L2 pixel format selection with the hardware DMA packing stage.

## Risks
Wrong pack-format values would produce corrupted YUYV/RGB/BGR buffers. The header does not encode semantic names for each format value, so callers use numeric shifts directly.

## Test/Build Signals
Build catches missing bit macros. Runtime validation is correct captured pixel format and stride for YUYV, RGB24, and BGR32 capture modes.
