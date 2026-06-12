# Research: sources/linux/arch/arm/include/asm/hardware/cache-b15-rac.h

## Purpose
Provides ARM-specific register definitions, bit masks, and helper declarations for the `cache-b15-rac.h` hardware block.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `b15_flush_kern_cache_all`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_HARDWARE_CACHE_B15_RAC_H`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `b15_flush_kern_cache_all` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.

## Integration Points
- Integration is hardware-facing: SoC support code and low-level drivers map these bit definitions onto MMIO registers or cache-controller programming sequences.
- Key integration hooks visible in this file are `b15_flush_kern_cache_all`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- Header guard `__ASM_ARM_HARDWARE_CACHE_B15_RAC_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
