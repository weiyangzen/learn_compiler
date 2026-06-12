# Research: sources/linux/arch/arm/include/asm/hardware/ssp.h

## Purpose
Provides ARM-specific register definitions, bit masks, and helper declarations for the `ssp.h` hardware block.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `ssp_write_word`, `ssp_read_word`, `ssp_flush`, `ssp_enable`, `ssp_disable`, `ssp_save_state`, `ssp_restore_state`, `ssp_init`, and 1 more.
- Important data structures include structs `ssp_state`.
- Notable macros or constants include `SSP_H`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `ssp_write_word`, `ssp_read_word`, `ssp_flush`, `ssp_enable`, and 5 more mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `ssp_state`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration is hardware-facing: SoC support code and low-level drivers map these bit definitions onto MMIO registers or cache-controller programming sequences.
- Key integration hooks visible in this file are `ssp_write_word`, `ssp_read_word`, `ssp_flush`, `ssp_enable`, `ssp_disable`, `ssp_save_state`, `ssp_restore_state`, `ssp_init`, and 1 more; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- Header guard `SSP_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
