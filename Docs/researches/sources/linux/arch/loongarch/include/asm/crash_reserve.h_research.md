# Research: sources/linux/arch/loongarch/include/asm/crash_reserve.h

## Purpose
Defines the LoongArch-side contract for crashkernel reservation constraints.

## Important APIs/Data Structures
- macros/constants: _LOONGARCH_CRASH_RESERVE_H, CRASH_ALIGN, CRASH_ADDR_LOW_MAX, CRASH_ADDR_HIGH_MAX
- functions/hooks: memblock_end_of_DRAM

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- externally provided symbols: memblock_end_of_DRAM

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
