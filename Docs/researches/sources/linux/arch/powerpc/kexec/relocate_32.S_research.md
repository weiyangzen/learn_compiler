# Research: sources/linux/arch/powerpc/kexec/relocate_32.S

## Purpose
This assembly file is the 32-bit PowerPC relocation trampoline for kexec. It switches execution into a safe addressing mode for the current CPU family, copies pages from the kexec indirection list into their destination addresses, flushes caches for self-modifying code safety, and then branches to the new kernel entry point.

## Important APIs/data structures
The only exported symbol is `relocate_new_kernel`, with `relocate_new_kernel_size` describing the blob size for callers that copy it into the reboot control buffer. The routine consumes the standard kexec page list encoding through flag bits such as destination, indirection, done, and source entries embedded in words fetched from `page_list`.

## Control flow
The top-level path is CPU-family specific. `CONFIG_PPC_85xx` includes `85xx_entry_mapping.S`; `CONFIG_44x` and `CONFIG_PPC_47x` install temporary 1:1 TLB mappings while keeping the MMU usable; the generic path disables translation by programming `SRR0/SRR1` and executing `rfi`. After address setup, the shared tail walks the indirection list, tracks current destination and source pages, copies one page at a time word by word while XORing a checksum and flushing dcache/icache, then invokes the new kernel start address with `PIR` in `r3`.

## Dependencies
The code depends on architecture register definitions from `<asm/reg.h>`, page constants from `<asm/page.h>`, MMU/TLB definitions from `<asm/mmu.h>`, and kexec constants from `<asm/kexec.h>`. It assumes CPU-specific TLB behavior for 44x and 47x cores and uses `rfi` transitions heavily.

## Integration points
Higher-level kexec code copies this trampoline into the reboot control page and calls it as position-independent code. The indirection-page protocol is shared with generic kexec image setup, and the final branch targets the architecture-specific new-kernel setup routine prepared elsewhere.

## Risks
This code runs with minimal services and no recovery path, so CPU-family assumptions must be exact. The mapping setup is delicate on 44x/47x because execution continues while TLBs are being rewritten. Any mismatch in indirection flags, cache flush ordering, or the physical entry-point computation can hang the machine or jump into partially copied code.

## Test/build signals
Build coverage comes from 32-bit PowerPC configurations, especially `CONFIG_44x`, `CONFIG_PPC_47x`, and `CONFIG_PPC_85xx`. Runtime signals are successful kexec reboot on those families and correct execution through the mapping transitions. The exported `relocate_new_kernel_size` symbol is also a build-time contract for users that embed the blob.
