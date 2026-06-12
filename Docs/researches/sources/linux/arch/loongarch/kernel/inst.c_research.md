# Research: sources/linux/arch/loongarch/kernel/inst.c

## Purpose
Provides instruction encoding/decoding helpers and runtime text generation utilities used by patching, probes, and control-flow simulation code.

## Important APIs/Data Structures
Key types: `pt_regs`, `loongarch_instruction`, `insn_copy`, `loongarch_gpr`. Key entry points: `DEFINE_RAW_SPINLOCK`, `simu_pc`, `simu_branch`, `raw_spin_lock_irqsave`, `raw_spin_unlock_irqrestore`, `flush_icache_range`, `lockdep_assert_cpus_held`, `emit_b`, `emit_bl`, `emit_break`.

## Control Flow
Main functions in this unit include `DEFINE_RAW_SPINLOCK`, `simu_pc`, `simu_branch`, `raw_spin_lock_irqsave`, `raw_spin_unlock_irqrestore`, `flush_icache_range`, `lockdep_assert_cpus_held`, `emit_b`, `emit_bl`, `emit_break`. The file mixes pure instruction synthesis helpers with coordinated runtime patching helpers that may stop CPUs, write new instructions, and flush I-cache so self-modifying kernel text becomes visible safely.

## Dependencies
Direct dependencies visible in this file include `linux/sizes.h`, `linux/uaccess.h`, `linux/set_memory.h`, `linux/stop_machine.h`, `asm/cacheflush.h`, `asm/inst.h`.

## Integration Points
It integrates with runtime text patching/tracing infrastructure, so instruction encoding rules, cache flushes, and probe safety all matter.

## Risks
Runtime text patching is fragile: wrong instruction sizing, wrong branch reach calculations, or missing I-cache maintenance can crash the kernel immediately.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.
