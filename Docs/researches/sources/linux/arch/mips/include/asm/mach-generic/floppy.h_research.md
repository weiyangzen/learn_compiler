# Research: sources/linux/arch/mips/include/asm/mach-generic/floppy.h

## Purpose
Provides small machine-local inline helpers or accessor macros that translate generic kernel operations into this platform’s register layout, bus semantics, or firmware conventions.

## Important APIs/Data Structures
Declared or inline entry points: `fd_inb()`, `inb_p()`, `fd_outb()`, `fd_enable_dma()`, `fd_disable_dma()`, `fd_request_dma()`, `request_dma()`, `fd_free_dma()`, `fd_clear_dma_ff()`, `fd_set_dma_mode()`.
Representative macros/constants: `__ASM_MACH_GENERIC_FLOPPY_H`, `fd_free_irq`.
Direct dependencies pulled in by the header: `linux/delay.h`, `linux/ioport.h`, `linux/sched.h`, `linux/linkage.h`, `linux/types.h`, `linux/mm.h`, `asm/bootinfo.h`, `asm/cachectl.h`.

## Control Flow
Control flow stays in the calling code; this header contributes short inline accessors that perform direct reads, writes, byte-lane swizzling, DMA setup, CMOS access, or synthesized register decoding.

## Dependencies
Depends on included Linux and MIPS low-level headers for types, I/O primitives, endianness helpers, DMA helpers, or CPU register access.

## Integration Points
Integration points are drivers and architecture code that need a zero-overhead platform adaptation layer. Inclusion usually happens through broader MIPS headers rather than directly from unrelated subsystems.
Generic floppy code calls these helpers through the architecture floppy interface, so the header effectively binds the common floppy driver to MIPS DMA, IRQ, and port-access primitives.

## Risks
Because these helpers are inlined into many call sites, mistakes propagate widely and can be hard to isolate. Risks include wrong address translation, incorrect endianness handling, and stale assumptions about CPU or firmware behavior.

## Test/Build Signals
Build signal is successful inlining and type-checking in all users. Runtime signals come from correct low-level I/O behavior on the target platform, such as working RTC, floppy, CSR, or CPUCFG access.
