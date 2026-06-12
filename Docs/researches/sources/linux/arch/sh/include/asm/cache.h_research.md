# Research: sources/linux/arch/sh/include/asm/cache.h

## Purpose
Architecture header for SuperH at `sources/linux/arch/sh/include/asm/cache.h`. It defines low-level CPU, memory-ordering, cache, or bit-manipulation interfaces that higher kernel layers compile against.

## Important APIs/Data Structures
- Data structures: `cache_info`.
- Key macros or constants: `__ASM_SH_CACHE_H`, `L1_CACHE_BYTES`, `ARCH_DMA_MINALIGN`, `__read_mostly`.

## Control Flow
`cache.h` is mostly declarative. Control flow is supplied by whichever SH boot, build, or subsystem code includes the declarations and then executes the resulting callbacks or macros.

## Dependencies
- Included headers: `<linux/init.h>`, `<cpu/cache.h>`.
- Observed subsystem dependencies: `DMA subsystem types`.

## Integration Points
- This header is pulled in by higher-level kernel code and by neighboring SH headers, so its inline contracts must remain ABI-stable within the architecture.

## Risks
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.
- Header changes propagate architecture-wide; incorrect inline assembly or macro semantics can break many translation units at once.

## Test/Build Signals
- These headers are exercised broadly by SH compilation. Compiler errors, asm constraint issues, or unexpected codegen changes are the main feedback channel.
