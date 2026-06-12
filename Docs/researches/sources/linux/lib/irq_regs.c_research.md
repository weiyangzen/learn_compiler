# Research: sources/linux/lib/irq_regs.c

## Purpose
This file provides the generic per-CPU storage for the current IRQ register frame when an architecture does not supply its own implementation.

## Important APIs and Data Structures
- `DEFINE_PER_CPU(struct pt_regs *, __irq_regs)` stores the active interrupt register pointer for each CPU.
- `EXPORT_PER_CPU_SYMBOL(__irq_regs)` exposes the per-CPU symbol to other kernel code and modules.

## Control Flow
There is no runtime control flow in the generic path. The file conditionally defines the per-CPU variable only when `ARCH_HAS_OWN_IRQ_REGS` is not set.

## Dependencies
It depends on `<linux/percpu.h>` for per-CPU storage, `<linux/export.h>` for symbol export, and `<asm/irq_regs.h>` for the architecture-facing declaration.

## Integration Points
Interrupt entry/exit code and helpers that retrieve current IRQ registers integrate with this symbol through the common IRQ register API. Architectures with specialized register handling define `ARCH_HAS_OWN_IRQ_REGS` and bypass this storage.

## Risks
Correctness depends on interrupt entry code setting and clearing the per-CPU pointer consistently. A stale or missing pointer can affect code that inspects IRQ context registers, but this file only provides storage and does not enforce lifecycle.

## Test/Build Signals
The primary build signal is whether `ARCH_HAS_OWN_IRQ_REGS` is defined. Runtime validation is indirect through interrupt handling and any architecture tests that inspect current IRQ register state.
