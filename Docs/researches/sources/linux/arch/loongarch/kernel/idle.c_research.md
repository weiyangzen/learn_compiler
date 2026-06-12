# Research: sources/linux/arch/loongarch/kernel/idle.c

## Purpose
Provides the C-visible arch idle hook that hands control to the low-level idle assembly path.

## Important APIs/Data Structures
Key entry points: `__arch_cpu_idle`, `raw_local_irq_disable`.

## Control Flow
Main functions in this unit include `__arch_cpu_idle`, `raw_local_irq_disable`. The C wrapper funnels the generic idle loop into the low-level assembly idle routine and leaves interrupt-window subtleties to `genex.S`.

## Dependencies
Direct dependencies visible in this file include `linux/cpu.h`, `linux/irqflags.h`, `asm/cpu.h`, `asm/idle.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.
