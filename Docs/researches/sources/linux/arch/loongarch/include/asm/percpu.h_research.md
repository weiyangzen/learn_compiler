# Research: sources/linux/arch/loongarch/include/asm/percpu.h

## Purpose
Defines the LoongArch-side contract for per-CPU access primitives. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: __my_cpu_offset, PERCPU_OP, __pcpu_op_1, __pcpu_op_2, __pcpu_op_4, __pcpu_op_8, _percpu_read, _percpu_write, __percpu_xchg, _protect_cmpxchg_local
- functions/hooks: set_my_cpu_offset, csr_write, BUILD_BUG, preempt_disable_notrace, preempt_enable_notrace
- inline ISA operations: .b, .h, .w, .d

## Control Flow
Inline helpers issue LoongArch instructions directly (.b, .h, .w, .d), so call flow stays short: the caller passes register or memory operands, the helper emits one or more ISA operations, and the result is returned immediately.

## Dependencies
- includes: <asm/cmpxchg.h>, <asm/loongarch.h>, <asm-generic/percpu.h>
- configuration toggles referenced directly: CONFIG_AS_HAS_EXPLICIT_RELOCS, CONFIG_64BIT, CONFIG_CPU_HAS_AMO

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
The main risk is silent concurrency breakage. Ordering hints, retry loops, or per-CPU assumptions that are slightly wrong can pass build-time checks but fail under SMP contention.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_AS_HAS_EXPLICIT_RELOCS, CONFIG_64BIT, CONFIG_CPU_HAS_AMO. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
