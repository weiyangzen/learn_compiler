# Research: sources/linux/arch/sh/include/asm/io.h

## Purpose
Exports the main SH I/O accessor surface, choosing between trapped, generic, or no-ioport implementations and providing memory-mapped I/O helpers.

## Important APIs/Data Structures
- Primary callable routines include `__raw_writesl`, `__raw_readsl`, `memcpy_fromio`, `memcpy_toio`, `memset_io`, `valid_phys_addr_range`, `valid_mmap_phys_addr_range`, `__set_io_port_base`.
- Important macros and constants include `__ASM_SH_IO_H`, `__IO_PREFIX`, `__raw_writeb(v,a)`, `__raw_writew(v,a)`, `__raw_writel(v,a)`, `__raw_writeq(v,a)`, `__raw_readb(a)`, `__raw_readw(a)`, ....
- Direct include dependencies visible in the file are `<linux/errno.h>`, `<asm/cache.h>`, `<asm/addrspace.h>`, `<asm/machvec.h>`, `<asm/page.h>`, `<linux/pgtable.h>`, `<asm/io_generic.h>`, `<asm-generic/pci_iomap.h>`, ....

## Control Flow
- The file's executable flow is concentrated in `__raw_writesl`, `__raw_readsl`, `memcpy_fromio`, `memcpy_toio`, `memset_io`, `valid_phys_addr_range`, ..., which are the main entry points other SH code reaches.
- The implementation contains retry or iteration constructs, which is typical for atomic-update loops, copy helpers, or scan-style primitives.
- Accessor calls are usually inlined into drivers or platform code, so ordering, aliasing, and accessor width are all decided by this header's definitions.

## Dependencies
- Direct include dependencies are `<linux/errno.h>`, `<asm/cache.h>`, `<asm/addrspace.h>`, `<asm/machvec.h>`, `<asm/page.h>`, `<linux/pgtable.h>`, `<asm/io_generic.h>`, `<asm-generic/pci_iomap.h>`, ....
- Compile-time behavior is gated by configuration symbols such as `CONFIG_GENERIC_IOMAP`, `CONFIG_HAS_IOPORT_MAP`, `CONFIG_MMU`.
- Cross-file linkage is visible through extern declarations like `sh_io_port_base`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Platform setup and drivers consume these I/O abstractions to reach SH memory-mapped or trapped devices with the right ordering.

## Risks
- I/O accessor mismatches can reorder or mis-size device transactions and are hard to validate without target hardware.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `__raw_writesl`, `__raw_readsl`, `memcpy_fromio`, `memcpy_toio`, `memset_io`, `valid_phys_addr_range`, ....
- Driver probe and device I/O on the corresponding SH platform are the practical validation path for these accessors or register definitions.
- File shape signal: this header is 291 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
