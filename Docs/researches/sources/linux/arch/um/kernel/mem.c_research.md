# Research: sources/linux/arch/um/kernel/mem.c

## Purpose
- Implements early UML memory initialization, KASAN shadow bring-up, page-directory allocation, zone limits, and readonly-data protection.

## Important APIs/Data Structures
- Primary callable surface includes `kasan_init`, `arch_mm_preinit`, `mem_init`, `arch_zone_limits_init`, `free_initmem`, `mark_rodata_ro`, `kmalloc`.

## Control Flow
- Early memory boot enters through `arch_mm_preinit()`, which enables generic KASAN support, maps the post-`brk` area into the UML address space, frees it to memblock, and publishes the low-PFN window.
- Later init stages are much thinner: `mem_init()` flips `kmalloc_ok`, `arch_zone_limits_init()` publishes the normal-zone upper bound, and `pgd_alloc()` clones kernel mappings into a fresh user page directory.
- Runtime helpers such as `uml_kmalloc()` and `mark_rodata_ro()` are small wrappers that expose common kernel allocation and host protection behavior to the rest of UML.

## Dependencies
- It directly includes `linux/stddef.h`, `linux/module.h`, `linux/memblock.h`, `linux/mm.h`, `linux/swap.h`, `linux/slab.h`, `linux/init.h`, `asm/sections.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Kernel-core dependencies show how this file plugs UML into generic Linux subsystems such as memory management, IRQ handling, boot parameter parsing, or procfs.

## Integration Points
- This file sits at the boundary between generic Linux MM code and the UML-specific address-space model exported from `as-layout.h` and `mem_user.h`.
- It also cooperates with the KASAN header definitions in `asm/kasan.h` and the physical-memory mapping logic in `physmem.c`.
- Other UML components consume its globals and helpers indirectly through generated offsets, page-table headers, and `um_malloc.h` declarations.

## Risks
- Early boot sequencing is the main hazard: the code assumes KASAN, `brk`, memblock, and reserved-address calculations happen in the right order before general allocation is turned on.
- The architecture keeps readonly kernel text/data in a host userspace process, so protection changes must align with the actual mapped ranges or the host process can fault unexpectedly.
- Page-directory cloning and protection-map tables are quiet infrastructure pieces where a small mismatch can manifest much later as MM or fault-handling bugs.

## Test/Build Signals
- The file contains no dedicated self-test logic, so validation comes from successful UML builds and the subsystem behavior that exercises these entry points at boot or runtime.
