# Research: sources/linux/arch/loongarch/include/asm/cmpxchg.h

## Purpose
Defines the LoongArch-side contract for atomic exchange and compare-exchange. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: __xchg_amo_asm, __xchg_llsc_asm, arch_xchg, __cmpxchg_asm, arch_cmpxchg_local, arch_cmpxchg, arch_cmpxchg64_local, arch_cmpxchg64, system_has_cmpxchg128, __arch_cmpxchg128
- functions/hooks: __xchg_small, __arch_xchg, __cmpxchg_small, __cmpxchg, __xchg_amo_asm, __xchg_llsc_asm, BUILD_BUG, __cmpxchg_asm, BUILD_BUG_ON, arch_cmpxchg_local

## Control Flow
The header selects among byte/halfword fixups, 32/64-bit AMO paths, and LL/SC retry loops based on operand size and CPU capabilities, then layers full-barrier and local variants over the same primitives.

## Dependencies
- includes: <linux/bits.h>, <linux/build_bug.h>, <asm/barrier.h>, <asm/cpu-features.h>, <asm-generic/cmpxchg-local.h>
- configuration toggles referenced directly: CONFIG_CPU_HAS_AMO, CONFIG_64BIT, CONFIG_AS_HAS_SCQ_EXTENSION

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
The main risk is silent concurrency breakage. Ordering hints, retry loops, or per-CPU assumptions that are slightly wrong can pass build-time checks but fail under SMP contention.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_CPU_HAS_AMO, CONFIG_64BIT, CONFIG_AS_HAS_SCQ_EXTENSION. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
