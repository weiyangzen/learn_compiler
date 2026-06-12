# Research: sources/linux/arch/m68k/kernel/head.S

## Purpose
This is the primary early boot assembly for MMU-enabled m68k systems. It consumes bootinfo records, classifies CPU/MMU/FPU state, builds the initial kernel mappings, enables the MMU and caches, and transfers control into the normal kernel startup path.

## Important APIs/data structures
Key entry points are `_stext`, `_start`, and `__start`. The file defines and fills early globals such as `m68k_cputype`, `m68k_mmutype`, `m68k_fputype`, `m68k_machtype`, `m68k_init_mapped_size`, `availmem`, and cache mode variables. Core helpers described in comments include `mmu_map`, `mmu_map_tt`, and table-allocation helpers for root/pointer/page tables.

## Control flow
`__start` initializes the stack, reads bootinfo tags, normalizes CPU type bits, computes cache policy, raises interrupt level, initializes serial/debug support, records the physical kernel base, maps the kernel, then applies machine-specific MMU mappings for Amiga, Atari, Q40, HP300, VME, Mac, and others. Later sections finish MMU/cache enablement, keep debug-console support available, and provide fixed data areas used by later C code.

## Dependencies
It includes Linux linkage/init/pgtable headers plus many `asm/bootinfo-*`, `asm/setup.h`, `asm/entry.h`, `asm/page.h`, and `asm/asm-offsets.h` definitions. It also includes `../mac/mac_penguin.S`.

## Integration points
This file seeds global architecture state later consumed by `setup_mm.c`, `vectors.c`, trap handlers, and relocation/fixup code. Its `.m68k_fixup` data is also relevant to module and kexec relocation paths.

## Risks
Behavior is heavily CPU- and machine-specific. Mistakes here usually fail before a recoverable console exists. Bootinfo corruption, incorrect cache policy, or wrong transparent translation setup can break paging, I/O visibility, or exception delivery very early.

## Test/build signals
The dense `#ifdef` structure and included platform fragments show that build coverage depends on many config combinations. There are no local self-tests; practical validation is successful boot on each supported machine class.
