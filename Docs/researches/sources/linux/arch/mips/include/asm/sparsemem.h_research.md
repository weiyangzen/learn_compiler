# Research: sources/linux/arch/mips/include/asm/sparsemem.h

## Purpose
This header defines the MIPS sparse-memory section geometry used by the generic sparsemem subsystem.

## Important APIs/Data Structures
There are no structs or functions. The substantive API is the pair of configuration-driven constants `SECTION_SIZE_BITS` and `MAX_PHYSMEM_BITS`, only exposed when `CONFIG_SPARSEMEM` is enabled. `SECTION_SIZE_BITS` is `29` for huge-TLB builds using 64 KiB pages and `28` otherwise; `MAX_PHYSMEM_BITS` is fixed at `48`.

## Control Flow
All behavior is compile-time. The preprocessor first checks whether sparsemem is enabled, then chooses the section size based on the combined presence of `CONFIG_MIPS_HUGE_TLB_SUPPORT` and `CONFIG_PAGE_SIZE_64KB`.

## Dependencies
The header depends only on configuration symbols supplied by the build system. Its values are consumed by the generic sparsemem code, so they must match the architecture’s memory-model constraints.

## Integration Points
MIPS memory initialization and generic sparsemem helpers integrate through these constants to size sections and validate physical-address range assumptions.

## Risks
Memory-model constants are deceptively important. A wrong section size changes sparsemem metadata granularity and can waste memory or misdescribe valid PFN ranges. Because the file is tiny, build coverage rather than local complexity is the main safeguard.

## Test/Build Signals
Build signal: successful sparsemem compilation across relevant page-size and huge-TLB configurations. Runtime signals are correct memory-section setup and stable sparsemem metadata on large-memory MIPS systems.
