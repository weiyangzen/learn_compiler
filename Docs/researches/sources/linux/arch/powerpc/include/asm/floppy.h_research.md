# Research: sources/linux/arch/powerpc/include/asm/floppy.h

## Purpose
Provides PowerPC-specific floppy-driver glue, mainly DMA and IRQ plumbing. The header hides whether transfers use real ISA DMA or an emulated virtual-DMA loop.

## Important APIs/Data Structures
- `struct fd_dma_ops` abstracts DMA disable/free/residue/setup operations.
- `fd_request_dma()` selects `virt_dma_ops` or `real_dma_ops`.
- `floppy_hardint()` is the virtual-DMA interrupt handler.
- Macros like `fd_inb`, `fd_outb`, `fd_enable_dma`, and `fd_dma_setup` connect the generic floppy driver to platform routines.

## Control Flow
- `fd_request_dma()` switches behavior based on `can_use_virtual_dma`.
- Virtual DMA uses `vdma_dma_setup()` to record state, then `floppy_hardint()` loops over data bytes by polling status and moving bytes through the FDC data port.
- Real DMA uses `hard_dma_setup()` to map the transfer buffer with `dma_map_single()`, program ISA DMA registers, and enable DMA.
- `fd_request_irq()` chooses the matching interrupt handler for the selected mode.

## Dependencies
- Depends on machine-specific floppy globals from `asm/machdep.h`.
- Uses PCI DMA helpers and `isa_bridge_pcidev` from `asm/ppc-pci.h`.
- Assumes generic floppy symbols like `floppy_interrupt`, `virtual_dma_port`, and floppy status constants are defined elsewhere.

## Integration Points
- The generic floppy driver includes this header to obtain architecture callbacks and constants.
- Real DMA mode integrates with the ISA bridge PCI device for DMA mapping.
- Virtual DMA mode avoids ISA DMA hardware entirely and instead piggybacks on the controller interrupt path.

## Risks
- State is held in file-scope statics, so ordering mistakes or reentrancy would be hard to debug.
- Virtual DMA is slow and depends on exact controller status semantics.
- Real DMA requires correct buffer mapping and unmapping; stale `bus_addr` reuse would corrupt I/O.

## Test/Build Signals
- Build coverage comes from floppy-driver compilation on PPC kernels.
- Functional validation is mostly runtime: IRQ registration, DMA setup, and transfer completion behavior.
- Mapping failures surface as `-ENOMEM` from `hard_dma_setup()`.
