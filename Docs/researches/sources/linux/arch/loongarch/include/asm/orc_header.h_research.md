# Research: sources/linux/arch/loongarch/include/asm/orc_header.h

## Purpose
Defines the LoongArch-side contract for ORC unwind table header emission. The file comment highlights the header is currently a 20-byte hash of the orc entry definition; see scripts/orc_hash.sh..

## Important APIs/Data Structures
- macros/constants: _ORC_HEADER_H, ORC_HEADER

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <linux/types.h>, <linux/compiler.h>, <asm/orc_hash.h>

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
