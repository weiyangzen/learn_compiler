# Research: sources/linux/arch/powerpc/mm/book3s32/Makefile

## Purpose
Kbuild file for 32-bit Book3S MMU support. It always builds the generic Book3S32 MMU/context code, then chooses hash or nohash low-level helpers based on the CPU family and optionally adds KUAP support.

## Important APIs/Data Structures
Important entries are `obj-y += mmu.o mmu_context.o`, the conditional `nohash_low.o` and `hash_low.o tlb.o` selections, and the `CONFIG_PPC_KUAP` gate for `kuap.o`. The file also disables branch profiling for `mmu.o` under KASAN.

## Control Flow
During build selection, all Book3S32 kernels get the C-level MMU code. 603-class systems add `nohash_low.o`, 604-class systems add the hash-table assembler and TLB flushing code, and KUAP-enabled builds add segment-protection setup.

## Dependencies
Depends on `CONFIG_PPC_BOOK3S_603`, `CONFIG_PPC_BOOK3S_604`, `CONFIG_PPC_KUAP`, and KASAN state.

## Integration Points
It is the glue that ties `mmu.c`, `mmu_context.c`, `hash_low.S`, `nohash_low.S`, `tlb.c`, and `kuap.c` into the right 32-bit image.

## Risks
The conditional low-level object selection is critical; choosing the wrong low-level MMU backend for a CPU family would break early memory management immediately.

## Test/Build Signals
Build signal is explicit in the object lists. The `KASAN_SANITIZE_mmu.o := n` and branch-profiling disable are also important build-time correctness signals.
