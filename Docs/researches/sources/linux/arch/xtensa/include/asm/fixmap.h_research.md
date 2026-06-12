# Research: sources/linux/arch/xtensa/include/asm/fixmap.h

## Purpose
Defines Xtensa fixed virtual-address slots used during early boot and MM setup.

## Important APIs/Data Structures
- Important macros/constants include `_ASM_FIXMAP_H`, `FIXADDR_END`, `FIXADDR_SIZE`, `FIXADDR_START`, `FIXADDR_TOP`.

## Control Flow
- Control flow is build-system driven rather than runtime-driven; make/Kbuild evaluates the assignments and targets in file order to decide artifacts and sub-build participation.
- The implementation also relies on macro-style helpers such as `FIXADDR_END`, `FIXADDR_SIZE`, `FIXADDR_START`, `FIXADDR_TOP`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `linux/threads.h`, `linux/pgtable.h`, `asm/kmap_size.h`, `asm-generic/fixmap.h`.
- Compile-time dependencies are gated by configuration symbols including `CONFIG_HIGHMEM`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Memory-management and cache/TLB coordination are a risk area because stale translations or incomplete maintenance can produce subtle failures.
- Concurrency and interrupt-context assumptions matter here; ordering bugs are likely to surface only under SMP or interrupt load.
- Configuration mistakes can silently exclude required code paths or combine incompatible options, so some integration risk sits in selection logic rather than runtime code.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/threads.h`, `linux/pgtable.h`, `asm/kmap_size.h`, `asm-generic/fixmap.h`.
- Compile-time behavior is steered by local macros such as `_ASM_FIXMAP_H`, `FIXADDR_END`, `FIXADDR_SIZE`, `FIXADDR_START`, `FIXADDR_TOP`.
- Configuration sensitivity is visible through `CONFIG_HIGHMEM`.
