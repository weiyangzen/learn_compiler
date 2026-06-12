# Research: sources/linux/arch/mips/mm/ioremap.c

## Purpose
This file implements the 32-bit MIPS `ioremap_prot()` and `iounmap()` path for mapping device memory into the kernel virtual address space.

## Important APIs/Data Structures
Important APIs are `ioremap_prot()` and `iounmap()`, together with the local RAM-check callback `__ioremap_check_ram()`. Key data concepts are KSEG1 direct mappings for the low uncached 512MB window and VM area mappings for everything else.

## Control Flow
The mapper first offers the request to `plat_ioremap()`, fixes up large physical addresses, rejects wraparound or zero-sized requests, then takes the KSEG1 fast path for uncached low-512MB mappings. Otherwise it requires the slab/vmalloc infrastructure to be live, rejects requests that overlap normal RAM, page-aligns the range, allocates a `VM_IOREMAP` area, and fills page tables with the requested cache attributes. `iounmap()` mirrors that logic by delegating to `plat_iounmap()` or `vunmap()` unless the address was a simple KSEG1 mapping.

## Dependencies
It depends on platform `plat_ioremap()`/`plat_iounmap()` hooks, vmalloc/page-table mapping helpers, RAM-range walking, and MIPS segment-address helpers. Visible compile-time dependencies include `<linux/export.h>`, `<asm/addrspace.h>`, `<asm/byteorder.h>`, `<linux/ioport.h>`, `<linux/sched.h>`, `<linux/slab.h>`, `<linux/vmalloc.h>`, `<linux/mm_types.h>`, ....

## Integration Points
This file integrates generic Linux IO mapping with MIPS segment semantics, platform override hooks, page-table helpers, and system-RAM walking to prevent accidental aliasing of normal memory as MMIO.

## Risks
The main risk is mapping the wrong thing with the wrong cache attribute. The explicit RAM rejection is there because remapping allocatable RAM as IO can corrupt memory, and the KSEG1 shortcut means the backend must distinguish direct-segment and vmalloc-based mappings correctly during unmap.

## Test/Build Signals
Build signals are successful selection under `CONFIG_32BIT` and clean linkage against vmalloc and IO helpers. Runtime signals are working MMIO mappings for both low direct-segment and paged mappings, plus warnings when a caller attempts to ioremap normal RAM.
