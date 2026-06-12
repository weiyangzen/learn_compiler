# Research: sources/linux/arch/powerpc/mm/nohash/tlb_low.S

## Purpose
- Implements the low-level assembly primitives for no-hash TLB invalidation and TLBCAM loading on 44x/47x, 85xx/BookE, and E500-class processors.
- Provides the hardware-facing instructions behind the higher-level flush interfaces exported from `tlb.c`.

## Important APIs/Data Structures
- Exports `_tlbil_all`, `_tlbil_pid`, `__tlbil_va`, `_tlbivax_bcast`, `loadcam_entry`, and `loadcam_multi` as global assembly symbols.
- Contains feature-section variants keyed off `MMU_FTR_USE_TLBILX`, `MMU_FTR_BIG_PHYS`, `CPU_FTR_476_DD2`, and BookE versus 44x processor families.

## Control Flow
- The 44x/47x path programs MMUCR, masks interrupts around `tlbsx` or `tlbivax`, and either clears a single matched entry or sweeps all sets and ways for global invalidation.
- The 85xx/BookE path chooses between legacy MMUCSR0 invalidation and `tlbilx`-based sequences, setting MAS6 when PID- or VA-scoped flushes are required.
- The E500 TLBCAM helpers build MAS registers from the `TLBCAM` array, optionally switch through an alternate address space, and bulk-load multiple entries safely.

## Dependencies
- Consumes architecture register definitions, feature-macro machinery, and assembler helper macros from PowerPC headers such as `ppc_asm.h` and `feature-fixups.h`.
- Is called directly by the C flush layer in `tlb.c` and by early MMU setup paths that bolt or reload CAM entries.

## Integration Points
- Serves as the hardware backend for `flush_tlb_mm()`, `flush_tlb_page()`, and the context-stealing paths in `mmu_context.c`.
- The `loadcam_*` entry points are part of early linear-map establishment used by E500/BookE boot code.

## Risks
- These paths rely on exact interrupt masking, barrier placement, and feature patching; mistakes are architecture-fatal and can manifest as stale translations or hangs.
- 47x global invalidation is expensive because the core lacks a simple full-flush instruction; callers that overuse `_tlbil_all` will pay a substantial cost.
- The assembly is split by compile-time CPU family, so unsupported configuration combinations fail at build time rather than degrading gracefully.

## Test/Build Signals
- The file is pure backend code with no direct logging; its main signal is successful linking of the exported symbols referenced from C.
- Feature-section annotations show the build/runtime matrix the kernel expects to support.
- Validation is largely indirect: boot-time MMU bring-up, SMP flush reliability, and E500 CAM programming all depend on these routines behaving correctly.
