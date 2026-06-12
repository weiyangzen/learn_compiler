# Research: sources/linux/arch/parisc/kernel/patch.c

## Purpose
`patch.c` implements PA-RISC runtime kernel text modification for cases where instruction memory may be read-only due to strict RWX protections. It provides the architecture backend for patching one or more 32-bit instructions safely, including stop-machine wrappers for globally visible text changes.

## Important APIs/Data Structures
The central data structure is `struct patch`, which bundles a target address, instruction buffer, and byte length for stop-machine execution. The key APIs are `__patch_text_multiple`, `__patch_text`, `patch_text`, and `patch_text_multiple`. Internal helpers `patch_map` and `patch_unmap` manage temporary writable aliases using `FIX_TEXT_POKE0`, `set_fixmap`, `clear_fixmap`, and a raw spinlock.

## Control Flow
`patch_text` and `patch_text_multiple` package the request into `struct patch` and execute it under `stop_machine_cpuslocked`, forcing a quiescent multi-CPU environment. The actual work happens in `patch_text_stop_machine`, which calls `__patch_text_multiple`. That low-level path first flushes the target region from kernel dcache, icache, and TLBs to remove aliases, then maps the destination page if strict RWX requires it. It copies instructions word by word, remapping on page boundaries when necessary, and flushes the fixmap alias's dcache and TLB state before unmapping.

## Dependencies
This file depends on PA-RISC cache/TLB helpers from `<asm/cacheflush.h>`, fixmap support from `<asm/fixmap.h>`, the arch text-patching API contract from `<asm/text-patching.h>`, and generic kernel facilities such as `stop_machine`, `virt_to_page`, `vmalloc_to_page`, `core_kernel_text`, and raw spinlocks. The `__kprobes` annotations avoid instrumentation recursion.

## Integration Points
The file is the bridge between generic kernel live-patching/jump-label/kprobe-style text modification logic and PA-RISC memory-management realities. It integrates directly with the cache maintenance assembly in `pacache.S` through `flush_kernel_dcache_range_asm` and `flush_kernel_icache_range_asm`, and with kernel/module RWX policy through `CONFIG_STRICT_KERNEL_RWX` and `CONFIG_STRICT_MODULE_RWX`.

## Risks
The correctness risks are cache coherency and aliasing. If the pre-patch or post-patch flush sequence is incomplete, CPUs may execute stale instructions. Page-boundary remapping is another sharp edge: a bug there could patch the wrong physical page or leave stale fixmap aliases behind. The use of `stop_machine_cpuslocked` makes the path safe but expensive, so accidental high-frequency use would have visible system-wide latency impact.

## Test/Build Signals
Build signals include matching symbol prototypes in the arch text-patching headers and successful compilation with or without strict RWX options. Runtime signals come from subsystems that patch instructions dynamically: kprobes, ftrace, static keys, or livepatch-like users should work without instruction fetch incoherency or page faults. There are no direct tests in the file; stable runtime patching is the effective validation signal.
