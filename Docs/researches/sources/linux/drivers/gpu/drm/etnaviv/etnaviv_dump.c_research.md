# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_dump.c

## Purpose
This file creates Etnaviv GPU devcoredumps after hangs. It captures registers, MMU state, the kernel ring, the hanging submit command buffer, active buffer objects, and a buffer-object physical-page map.

## Important APIs/Data Structures
The main API is `etnaviv_core_dump`. Supporting structures include `struct core_dump_iterator`, `struct etnaviv_dump_object_header`, `struct etnaviv_dump_registers`, and the `etnaviv_dump_registers[]` register list. The module parameter `dump_core` gates whether a dump is captured.

## Control Flow
`etnaviv_core_dump` first enforces one-shot dump capture by clearing `etnaviv_dump_core`. It locks the submit MMU context, computes MMU dump size and total file size, accounts for headers and all submitted BOs, allocates one vmalloc buffer, emits headers plus register/MMU/ring/command-buffer sections, then unlocks the MMU. If BOs exist it emits a BOMAP section, walks each submitted object to collect page physical addresses and copy vmap'd object data, emits a BO section per object, appends an end marker, and hands the buffer to `dev_coredumpv`.

## Dependencies
The file depends on Linux devcoredump and module parameter APIs, Etnaviv command buffers, dump format definitions, GEM object page/vmap helpers, GPU register access, MMU dump helpers, scheduler submit state, and generated state register macros.

## Integration Points
Hang recovery paths call `etnaviv_core_dump` with the failing `struct etnaviv_gem_submit`. External tooling can parse the emitted dump using the object headers and type tags defined in `etnaviv_dump.h`.

## Risks
Dump allocation uses `GFP_NOWAIT` and can fail under memory pressure, especially because it includes full BO contents. Capturing BO pages and vmaps while the GPU is hung can expose stale or partially written data. The one-shot module parameter prevents dump storms but may hide later hangs until manually rearmed.

## Test/Build Signals
Build signals include devcoredump support selected by Kconfig and local MMU/GEM helper linkage. Runtime signals include a devcoredump file after the first hang, register/MMU/ring/CMD/BO sections with valid magic headers, warnings when allocation fails, and `dump_core` controlling repeated capture.
