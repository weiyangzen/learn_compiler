# Research: sources/linux/arch/mips/include/asm/dsp.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Inline helpers include `__init_dsp()`, `init_dsp()`. The macro surface is anchored by `DSP_DEFAULT`, `DSP_MASK`, `save_dsp`, `restore_dsp`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `__init_dsp()`, `init_dsp()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `asm/cpu.h`, `asm/cpu-features.h`, `asm/hazards.h`, `asm/mipsregs.h`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong.

## Test/Build Signals
The header is 81 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.
