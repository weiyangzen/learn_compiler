# Research: sources/linux/arch/loongarch/include/asm/idle.h

## Purpose
Defines the LoongArch-side contract for CPU idle entry hook. The file comment highlights __asm_idle_h.

## Important APIs/Data Structures
- functions/hooks: __arch_cpu_idle

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <linux/linkage.h>
- externally provided symbols: __arch_cpu_idle

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
