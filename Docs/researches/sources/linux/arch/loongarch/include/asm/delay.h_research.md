# Research: sources/linux/arch/loongarch/include/asm/delay.h

## Purpose
Defines the LoongArch-side contract for busy-wait delay primitives. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: ndelay, udelay, MAX_UDELAY_MS
- functions/hooks: __delay, __ndelay, __udelay
- inline ISA operations: usecs

## Control Flow
Inline helpers issue LoongArch instructions directly (usecs), so call flow stays short: the caller passes register or memory operands, the helper emits one or more ISA operations, and the result is returned immediately.

## Dependencies
- includes: <linux/param.h>
- externally provided symbols: __delay, __ndelay, __udelay

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
