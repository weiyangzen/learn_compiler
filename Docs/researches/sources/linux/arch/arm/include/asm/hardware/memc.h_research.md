# Research: sources/linux/arch/arm/include/asm/hardware/memc.h

## Purpose
Provides ARM-specific register definitions, bit masks, and helper declarations for the `memc.h` hardware block.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `memc_write`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `VDMA_ALIGNMENT`, `VDMA_XFERSIZE`, `VDMA_INIT`, `VDMA_START`, `VDMA_END`, `video_set_dma`.
- Extern symbols referenced or declared here include `memc_write`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `memc_write` mostly compute simple values inline or forward work to out-of-line implementations.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.

## Integration Points
- Integration is hardware-facing: SoC support code and low-level drivers map these bit definitions onto MMIO registers or cache-controller programming sequences.
- Key integration hooks visible in this file are `memc_write`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- This file does not expose a conventional self-named include guard, so safe inclusion depends more on include discipline and the surrounding build context.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
