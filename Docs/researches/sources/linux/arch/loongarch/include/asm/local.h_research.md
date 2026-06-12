# Research: sources/linux/arch/loongarch/include/asm/local.h

## Purpose
Defines the LoongArch-side contract for local_t atomic operations. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: _ARCH_LOONGARCH_LOCAL_H, LOCAL_INIT, local_read, local_set, local_add, local_sub, local_inc, local_dec, local_xchg, local_inc_not_zero
- typedefs/aliases: a
- functions/hooks: local_add_return, local_sub_return, local_cmpxchg, local_try_cmpxchg, local_add_unless, cmpxchg_local, try_cmpxchg_local

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as local_add_return, local_sub_return, local_cmpxchg, local_try_cmpxchg, local_add_unless, cmpxchg_local. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/percpu.h>, <linux/bitops.h>, <linux/atomic.h>, <asm/asm.h>, <asm/cmpxchg.h>
- configuration toggles referenced directly: CONFIG_CPU_HAS_AMO

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
The main risk is silent concurrency breakage. Ordering hints, retry loops, or per-CPU assumptions that are slightly wrong can pass build-time checks but fail under SMP contention.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_CPU_HAS_AMO. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
