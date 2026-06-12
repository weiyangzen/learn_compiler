# Research: sources/linux/arch/loongarch/include/asm/kdebug.h

## Purpose
Defines the LoongArch-side contract for debugger trap classifications. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- enums: die_val

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <linux/notifier.h>

## Integration Points
Integrated by kernel observability and debug features. Tracing, probes, breakpoints, and BUG/WARN handling all patch or interpret LoongArch instructions through this header.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
