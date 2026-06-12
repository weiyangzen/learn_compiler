# Research: sources/linux/sound/soc/amd/yc/acp6x.h

## Purpose
This private header centralizes ACP6x Yellow Carp constants, register access helpers, shared stream/device structures, and the `snd_amd_acp_find_config()` declaration used by the ACP6x PCI and PDM DMA drivers.

## Important APIs and Data Structures
Important constants define the PCI device ID, ACP physical/register range, device count, PDM mode, power/reset masks, interrupt masks, PDM controls, buffer constraints, SRAM PTE layout, and runtime PM autosuspend delay. `struct pdm_dev_data` holds the MMIO base and active capture stream. `struct pdm_stream_instance` tracks DMA pages, channel count, DMA address, initial byte count, and base. `union acp_pdm_dma_count` assembles the 64-bit hardware byte counter. Inline APIs are `acp6x_readl()` and `acp6x_writel()`.

## Control Flow
The header has no standalone flow. The accessors translate absolute ACP register offsets by subtracting `ACP6x_PHY_BASE_ADDRESS`, allowing callers to write `base + ACP_REGISTER` while ultimately accessing the mapped BAR-relative offset.

## Dependencies
It includes `acp6x_chip_offset_byte.h` for the register map and relies on Linux MMIO primitives, bit macros, DMA address types, PCI declarations, and ALSA PCM types through includers.

## Integration Points
`pci-acp6x.c` uses the constants for PCI probing, power/reset, child-device creation, and interrupt routing. `acp6x-pdm-dma.c` uses the PCM constraints, PDM masks, stream structures, and accessors.

## Risks
The accessor convention is subtle: callers must pass `mapped_base + absolute_register_offset`. Passing a normal BAR-relative offset would underflow the pointer arithmetic. Fixed buffer and channel constants limit hardware exposure to the known DMIC capture use case.

## Test and Build Signals
Build signals are successful inclusion from both PCI and PDM DMA sources with all register macros resolved. Runtime signals include correct ACP reset polling, interrupt bit handling, ATU setup, and stable pointer reads from the PDM linear position counter.
