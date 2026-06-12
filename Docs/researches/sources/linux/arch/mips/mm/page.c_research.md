# Research: sources/linux/arch/mips/mm/page.c

## Purpose
This file synthesizes architecture-tuned `clear_page` and `copy_page` implementations at boot and optionally replaces them with SiByte DMA-backed page operations.

## Important APIs/Data Structures
Important structures and APIs are the uasm label/relocation arrays, the prefetch and cache-line tuning globals, `build_clear_page()`, `build_copy_page()`, the helper emitters such as `build_clear_store()`, `build_copy_load()`, and the runtime page operation entry points `clear_page()` / `copy_page()` when `CONFIG_SIBYTE_DMA_PAGEOPS` is enabled.

## Control Flow
At boot the generator inspects CPU width, cache-line size, prefetch capability, and errata state to choose loop shapes and prefetch distances. It then emits instructions directly into the placeholder regions exported by `page-funcs.S`, resolves relocations, and logs the synthesized code in debug builds. On SiByte DMA-pageops configurations, the file additionally provides alternative `clear_page()` / `copy_page()` implementations that drive per-CPU DMA descriptors when both source and destination pages reside in KSEG0.

## Dependencies
It depends on CPU feature detection, cache topology from the active backend, the micro-assembler library, and the writable template symbols provided by `page-funcs.S`. Visible compile-time dependencies include `<linux/kernel.h>`, `<linux/sched.h>`, `<linux/smp.h>`, `<linux/mm.h>`, `<linux/proc_fs.h>`, `<asm/bugs.h>`, `<asm/cacheops.h>`, `<asm/cpu-type.h>`, ....

## Integration Points
This file integrates with `page-funcs.S` for patchable text slots, with the active cache backend for line-size and erratum information, and with the rest of the MM subsystem through the standard `clear_page` / `copy_page` interfaces used by page allocation and copying code.

## Risks
The risks are generator correctness and size constraints. Wrong emitted code can silently corrupt page contents at a very low level, and the generated loops must fit the reserved assembly slots while also respecting CPU-specific hazards such as R4600 cacheop quirks or limited prefetch offsets on R6.

## Test/Build Signals
Build signals are successful compilation against uasm plus the runtime `Synthesized clear page handler` / `Synthesized copy page handler` debug messages when enabled. Runtime signals are correct page clearing/copying across CPUs with different cache and prefetch capabilities, and correct fallback/usage of the DMA fast path on SiByte systems.
