# Research: sources/linux/arch/loongarch/include/asm/mmu.h

## Purpose
Defines the LoongArch-side contract for MMU context container. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- typedefs/aliases: vdso

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <linux/atomic.h>, <linux/spinlock.h>

## Integration Points
Integrated by the memory-management stack. Page-table setup, TLB management, direct-map access, sanitizers, and huge-page code all depend on these definitions being internally consistent.

## Risks
Address-translation mistakes are high impact here. Wrong PFN math, ASID handling, or fixmap boundaries can destabilize boot, corrupt memory, or create hard-to-reproduce TLB bugs.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
