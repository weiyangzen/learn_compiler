# Research: sources/linux/arch/m68k/coldfire/cache.c

## Purpose
This file provides a single low-level cache maintenance helper for ColdFire parts that support cache line push operations. Its job is to push dirty data-cache lines back to memory.

## Important APIs/Data Structures
- `mcf_cache_push()`: iterates over ways and line offsets and emits the `cpushl` instruction via raw opcode encoding.
- `CACHE_PUSH`, `CACHE_LINE_SIZE`, `DCACHE_SIZE`, and `CACHE_WAYS`: compile-time constants controlling whether the helper exists and how it scans the cache.

## Control Flow
When `CACHE_PUSH` is defined, `mcf_cache_push()` clears `d0`, walks each cache way, walks each line offset inside the way, executes `.word 0xf468` as the cache push instruction, and repeats until every way has been flushed.

## Dependencies
The implementation depends on ColdFire cache geometry macros from architecture headers and inline assembly support from the toolchain. The comment notes that older GAS versions do not understand the mnemonic directly, so the opcode is emitted manually.

## Integration Points
Other low-level ColdFire code can call `mcf_cache_push()` when it needs writeback semantics before DMA, reset, or debugger interactions. There is no registration hook; the symbol simply exists when the platform headers request it.

## Risks
This code is entirely architecture-specific and assumes the cache geometry constants match the actual hardware. Because it uses a raw opcode instead of a named mnemonic, toolchain or CPU mismatches can be harder to diagnose.

## Test/Build Signals
- The function only builds when `CACHE_PUSH` is enabled by the architecture configuration.
- There are no tests; validation is indirect through correct DMA or memory-observability behavior on affected hardware.
- Build-time success mainly proves the inline assembly accepted the raw opcode and register constraints.
