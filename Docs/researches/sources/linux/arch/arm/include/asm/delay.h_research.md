# Research: sources/linux/arch/arm/include/asm/delay.h

## Purpose
Delay routines, using a pre-computed "loops_per_second" value. Loop (or tick) based delay:

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `__bad_udelay`, `__loop_delay`, `__loop_udelay`, `__loop_const_udelay`, `register_current_timer_delay`.
- Important data structures include structs `delay_timer`.
- Notable macros or constants include `__ASM_ARM_DELAY_H`, `MAX_UDELAY_MS`, `UDELAY_MULT`, `UDELAY_SHIFT`, `__delay`, `__udelay`, `__const_udelay`, `udelay`, and 1 more.
- Extern symbols referenced or declared here include `__bad_udelay`, `__loop_delay`, `__loop_udelay`, `__loop_const_udelay`, `register_current_timer_delay`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- Runtime behavior is thin in the header itself: helpers such as `__bad_udelay`, `__loop_delay`, `__loop_udelay`, `__loop_const_udelay`, and 1 more mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `asm/page.h`, `asm/param.h`.
- Struct-level dependencies visible here include `delay_timer`; some are full definitions while others are forward declarations used to keep coupling low.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `__bad_udelay`, `__loop_delay`, `__loop_udelay`, `__loop_const_udelay`, `register_current_timer_delay`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_ARM_DELAY_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
