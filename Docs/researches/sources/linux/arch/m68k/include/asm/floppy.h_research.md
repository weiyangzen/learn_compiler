# Research: sources/linux/arch/m68k/include/asm/floppy.h

## Purpose
Provides the m68k-specific floppy glue layer, mainly for Q40 and Sun3x systems, by adapting Linux's generic floppy driver to local IRQ, I/O, and pseudo-DMA behavior.

## Important APIs/Data Structures
- Exports `floppy_hardint()` and defines inline helpers such as `fd_inb()`, `fd_outb()`, `fd_request_irq()`, `m68k_floppy_init()`, and virtual-DMA helpers backed by `vmalloc()`.
- Tracks transfer state through static globals like `virtual_dma_count`, `virtual_dma_addr`, `virtual_dma_mode`, and `doing_pdma`.

## Control Flow
- Initialization goes through `FDC1`, which expands to `m68k_floppy_init()` and selects Q40 or Sun3x setup.
- Runtime I/O paths branch on `MACH_IS_Q40` and `MACH_IS_SUN3X`; interrupt handling either delegates immediately to `floppy_interrupt()` or drains programmed-DMA bytes before doing so.

## Dependencies
- Includes `asm/io.h`, `linux/vmalloc.h`, and `asm/sun3xflop.h`.
- Relies on external kernel symbols such as `dma_spin_lock`, `request_irq()`, `free_irq()`, `floppy_interrupt()`, and Sun3x-specific helpers.

## Integration Points
- Consumed by the floppy subsystem as the architecture-specific backend for controller access, DMA emulation, and IRQ setup.
- Couples to machine detection macros and to ISA-style floppy register definitions like `FD_STATUS` and `FD_DATA`.

## Risks
- Static transfer globals make correctness depend on strict serialized use around the DMA spinlock.
- Unsupported machine types fall through to inert defaults or `-ENXIO`, so misconfigured platform selection can silently disable floppy support.

## Test/Build Signals
- Build success depends on Q40/Sun3x support headers and symbols being present.
- Useful validation signals are successful compilation of the floppy driver on `CONFIG_Q40` or `CONFIG_SUN3X`, plus boot/runtime confirmation that IRQ registration and PDMA transfers complete.
