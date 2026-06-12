# Research: sources/linux/arch/loongarch/include/asm/irqflags.h

## Purpose
Defines the LoongArch-side contract for local interrupt save/restore primitives. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- functions/hooks: arch_local_irq_enable, arch_local_irq_disable, arch_local_irq_save, arch_local_irq_restore, arch_local_save_flags, arch_irqs_disabled_flags, arch_irqs_disabled
- inline ISA operations: csrxchg, csrrd

## Control Flow
Inline helpers issue LoongArch instructions directly (csrxchg, csrrd), so call flow stays short: the caller passes register or memory operands, the helper emits one or more ISA operations, and the result is returned immediately.

## Dependencies
- includes: <linux/compiler.h>, <linux/stringify.h>, <asm/loongarch.h>

## Integration Points
Integrated by the interrupt and exception entry code, where the saved register frame, local IRQ state, vector dispatch, and deferred IRQ work all need a shared architecture vocabulary.

## Risks
The main risk is silent concurrency breakage. Ordering hints, retry loops, or per-CPU assumptions that are slightly wrong can pass build-time checks but fail under SMP contention.

## Test/Build Signals
Signals come from architecture build coverage and from runtime fault, tracing, or interrupt paths reaching the expected handlers without corrupting the saved register frame.
