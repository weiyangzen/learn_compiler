# Research: sources/linux/arch/arm/include/asm/fiq.h

## Purpose
Support for FIQ on ARM architectures. NOTE: The FIQ mode registers are not magically preserved across

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `claim_fiq`, `release_fiq`, `set_fiq_handler`, `enable_fiq`, `disable_fiq`, `__set_fiq_regs`, `__get_fiq_regs`, `set_fiq_regs`.
- Important data structures include structs `fiq_handler`.
- Notable macros or constants include `__ASM_FIQ_H`.
- Extern symbols referenced or declared here include `claim_fiq`, `release_fiq`, `set_fiq_handler`, `enable_fiq`, `disable_fiq`, `__set_fiq_regs`, and 1 more.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `claim_fiq`, `release_fiq`, `set_fiq_handler`, `enable_fiq`, and 4 more mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `asm/ptrace.h`.
- Struct-level dependencies visible here include `fiq_handler`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration is in privileged control paths such as exceptions, interrupts, tracing, debugging, or virtualization handoff.
- Key integration hooks visible in this file are `claim_fiq`, `release_fiq`, `set_fiq_handler`, `enable_fiq`, `disable_fiq`, `__set_fiq_regs`, `__get_fiq_regs`, `set_fiq_regs`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_FIQ_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
