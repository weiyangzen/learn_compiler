# Research: sources/linux/arch/powerpc/include/asm/nohash/mmu.h

## Purpose
Acts as the nohash MMU selector header, routing the build to the correct 44x, e500/Book3E, or 8xx MMU definition set.

## Important APIs/data structures
- Compile-time selection among `asm/nohash/32/mmu-44x.h`, `asm/nohash/mmu-e500.h`, and `asm/nohash/32/mmu-8xx.h`.

## Control flow
There is no runtime logic. The build chooses exactly one MMU family branch based on Kconfig and thereby defines the active `mm_context_t`, page-size helpers, and TLB constants for the rest of the nohash tree.

## Dependencies
Depends entirely on Kconfig symbols `CONFIG_44x`, `CONFIG_PPC_E500`, and `CONFIG_PPC_8xx`.

## Integration points
Included by higher-level paging headers such as `asm/pgtable.h` and `asm/page.h` to abstract away MMU-family differences.

## Risks
If multiple or incorrect Kconfig combinations are selected, the wrong MMU contract would be compiled into the rest of the architecture code.

## Test/build signals
The main signal is successful preprocessing/build for each supported nohash platform family.
