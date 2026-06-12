# Research: sources/linux/arch/mips/include/asm/ginvt.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Notable enums include `enum ginvt_type`. Inline helpers include `ginvt()`, `ginvt_full()`, `ginvt_va()`, `ginvt_mmid()`, `ginvt_va_mmid()`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `ginvt()`, `ginvt_full()`, `ginvt_va()`, `ginvt_mmid()`, `ginvt_va_mmid()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `asm/mipsregs.h`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong.

## Test/Build Signals
The header is 59 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.
