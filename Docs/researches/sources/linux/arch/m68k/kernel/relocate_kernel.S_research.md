# Research: sources/linux/arch/m68k/kernel/relocate_kernel.S

## Purpose
This assembly stub performs the non-returning relocation phase of m68k kexec after the old kernel has decided to jump into a new image.

## Important APIs/data structures
The main entry points are `relocate_new_kernel` and `relocate_new_kernel_size`. Inputs are a segment-indirection list pointer, the new kernel start address, and packed CPU/MMU flags. It also emits `.m68k_fixup` metadata for `virt_to_phys()` patching.

## Control flow
The stub decodes the MMU type, disables translation differently for 68851/68030 versus 68040/68060, and jumps into a physically addressed copy loop. It walks relocation entries, follows indirections, tracks destination/source pages, copies pages a cacheline block at a time, then flushes caches according to CPU type and finally jumps to the new kernel entry point.

## Dependencies
It depends on constants from `asm/asm-offsets.h`, `asm/page.h`, and `asm/setup.h`, plus the caller in `machine_kexec.c`.

## Integration points
`machine_kexec.c` copies this code into a control-code page and invokes it. The fixup model matches other m68k relocation users such as module fixups.

## Risks
This code runs after interrupts are disabled and MMU state is being dismantled. Any error in entry decoding, physical address patching, or copy ordering can leave the machine without either kernel functioning.

## Test/build signals
`relocate_new_kernel_size` gives build-time size accounting to the C side. Real validation is successful kexec across supported CPU/MMU variants.
