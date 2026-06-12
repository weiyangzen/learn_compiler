# Research: sources/linux/arch/arm/include/asm/mach/irq.h

## Purpose
Defines the ARM machine-layer interface for `irq.h`, allowing board or platform code to plug machine-specific behavior into generic ARM code.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `init_FIQ`, `show_fiq_list`.
- Important data structures include structs `seq_file`.
- Notable macros or constants include `__ASM_ARM_MACH_IRQ_H`, `do_bad_IRQ`.
- Extern symbols referenced or declared here include `init_FIQ`, `show_fiq_list`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `init_FIQ`, `show_fiq_list` mostly compute simple values inline or forward work to out-of-line implementations.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- Direct includes are `linux/irq.h`.
- Struct-level dependencies visible here include `seq_file`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration is platform-facing: machine descriptors, board support code, and early boot setup consume this interface to attach platform-specific behavior to generic ARM paths.
- Key integration hooks visible in this file are `init_FIQ`, `show_fiq_list`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_ARM_MACH_IRQ_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
