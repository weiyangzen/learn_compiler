# Research: sources/linux/arch/arm/include/asm/hardware/scoop.h

## Purpose
Definitions for the SCOOP interface found on various Sharp PDAs

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `reset_scoop`, `read_scoop_reg`, `write_scoop_reg`.
- Important data structures include structs `scoop_config`, `scoop_pcmcia_dev`, `scoop_pcmcia_config`.
- Notable macros or constants include `SCOOP_MCR`, `SCOOP_CDR`, `SCOOP_CSR`, `SCOOP_CPR`, `SCOOP_CCR`, `SCOOP_IRR`, `SCOOP_IRM`, `SCOOP_IMR`, and 20 more.
- Extern symbols referenced or declared here include `platform_scoop_config`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `reset_scoop`, `read_scoop_reg`, `write_scoop_reg` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `scoop_config`, `scoop_pcmcia_dev`, `scoop_pcmcia_config`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration is hardware-facing: SoC support code and low-level drivers map these bit definitions onto MMIO registers or cache-controller programming sequences.
- Key integration hooks visible in this file are `platform_scoop_config`, `reset_scoop`, `read_scoop_reg`, `write_scoop_reg`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- This file does not expose a conventional self-named include guard, so safe inclusion depends more on include discipline and the surrounding build context.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
