# Research: sources/linux/arch/loongarch/include/asm/cacheops.h

## Purpose
Defines the LoongArch-side contract for cache operation encodings. The file comment highlights cache operations for the cache instruction. copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: CacheOp_Cache, CacheOp_Op, Cache_LEAF0, Cache_LEAF1, Cache_LEAF2, Cache_LEAF3, Cache_LEAF4, Cache_LEAF5, Index_Invalidate, Index_Writeback_Inv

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
