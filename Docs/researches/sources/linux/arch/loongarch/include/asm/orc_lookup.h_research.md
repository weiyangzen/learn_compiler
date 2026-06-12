# Research: sources/linux/arch/loongarch/include/asm/orc_lookup.h

## Purpose
Defines the LoongArch-side contract for ORC lookup table bounds. The file comment highlights this is a lookup table for speeding up access to the .orc_unwind table. given an input address offset, the corresponding lookup table entry specifies a subset of the .orc_unwind table to search. each block represents the end of the previous range and the start of the.

## Important APIs/Data Structures
- macros/constants: _ORC_LOOKUP_H, LOOKUP_BLOCK_ORDER, LOOKUP_BLOCK_SIZE, LOOKUP_START_IP, LOOKUP_STOP_IP

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- Dependencies are mostly implicit kernel compile-time context: LoongArch types, core mm/irq helpers, and the consumers that include this header.

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
