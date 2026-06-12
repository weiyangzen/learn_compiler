# Research: sources/linux/arch/loongarch/include/asm/cpu.h

## Purpose
Defines the LoongArch-side contract for CPU family and feature bit definitions. The file comment highlights cpu.h: values of the prid register used to match up various loongarch cpu types. copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: PRID_COMP_MASK, PRID_COMP_LOONGSON, PRID_SERIES_MASK, PRID_SERIES_LA132, PRID_SERIES_LA264, PRID_SERIES_LA364, PRID_SERIES_LA464, PRID_SERIES_LA664, PRID_PRODUCT_MASK, LOONGARCH_CPU_ISA_LA32R
- enums: cpu_type_enum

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
