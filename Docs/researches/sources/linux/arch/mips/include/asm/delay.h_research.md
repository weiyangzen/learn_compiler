# Research: sources/linux/arch/mips/include/asm/delay.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Exported entry points include `__delay()`, `__ndelay()`, `__udelay()`. The macro surface is anchored by `ndelay`, `udelay`, `MAX_UDELAY_MS`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `__delay()`, `__ndelay()`, `__udelay()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are `linux/param.h`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 32 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.
