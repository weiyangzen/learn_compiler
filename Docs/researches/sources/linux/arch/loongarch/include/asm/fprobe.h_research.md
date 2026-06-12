# Research: sources/linux/arch/loongarch/include/asm/fprobe.h

## Purpose
Defines the LoongArch-side contract for fprobe header encoding policy. The file comment highlights explicitly undef arch_define_encode_fprobe_header, because loongarch does not have enough number of fixed msbs of the address of kernel objects for encoding the size of data in fprobe_header. use 2-entries encoding instead..

## Important APIs/Data Structures
- The file is mostly a narrow ABI surface: include guards, includes, and architecture constants rather than many callable APIs.

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- Dependencies are mostly implicit kernel compile-time context: LoongArch types, core mm/irq helpers, and the consumers that include this header.

## Integration Points
Integrated by kernel observability and debug features. Tracing, probes, breakpoints, and BUG/WARN handling all patch or interpret LoongArch instructions through this header.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
