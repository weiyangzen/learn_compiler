# Research: sources/linux/arch/alpha/include/asm/floppy.h

## Purpose
This header provides Alpha-specific glue for the generic floppy driver, wiring floppy register access, IRQ/DMA setup, and PCI DMA mapping behavior into Alpha conventions.

## Important APIs/data structures
- Port macros: `fd_inb`, `fd_outb`.
- DMA/IRQ helper macros: `fd_enable_dma`, `fd_request_dma`, `fd_set_dma_addr`, `fd_request_irq`, etc.
- `alpha_fd_dma_setup(addr, size, mode, io)`: PCI-aware DMA mapping helper used when `CONFIG_PCI` is enabled.
- Controller defaults: `FDC1`, `FDC2`, floppy type constants, `N_FDC`, `N_DRIVE`.
- `virtual_dma_init()`: no-op stub for Alpha.

## Control flow
On PCI systems, `alpha_fd_dma_setup()` caches the last mapping triple `(addr, size, direction)`. If the next request differs, it unmaps the previous DMA mapping from `isa_bridge->dev`, maps the new buffer with `dma_map_single`, programs the legacy ISA DMA controller (`fd_clear_dma_ff`, `fd_set_dma_mode`, `set_dma_addr`, `fd_set_dma_count`), sets `virtual_dma_port`, and enables DMA. Repeated identical transfers reuse the existing DMA mapping.

## Dependencies
- Legacy DMA helpers from `asm/dma.h` and I/O port access from `asm/io.h`.
- Generic floppy driver symbols such as `floppy_interrupt`, `FLOPPY_DMA`, `FLOPPY_IRQ`, `isa_bridge`, and `virtual_dma_port`.
- `linux/pci.h` when PCI support is enabled.

## Integration points
- Included by the generic floppy driver to adapt it to Alpha.
- Bridges legacy ISA-style floppy semantics with Alpha PCI DMA mapping and ISA bridge devices.

## Risks
- The cached DMA mapping optimization assumes serialized floppy usage; concurrent or reentrant use would be problematic.
- The Alpha comment notes CMOS drive-type information is not usable, so drive typing is hard-coded.
- DMA direction selection is inverted from `DMA_MODE_READ` semantics in a way callers must understand.

## Test/build signals
- Build signal is successful floppy-driver compilation on Alpha.
- Runtime signals include working floppy transfers and correct DMA mapping/unmapping on PCI-backed Alpha systems.
