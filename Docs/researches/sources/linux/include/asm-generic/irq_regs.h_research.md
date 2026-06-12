# Research: sources/linux/include/asm-generic/irq_regs.h

## Purpose
Provides generic per-CPU IRQ register tracking helpers for interrupt entry/exit code.

## Important APIs/Data Structures
- Data declarations: struct `pt_regs`.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation.

## Dependencies
- Includes: `<linux/percpu.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It connects architecture interrupt state with generic IRQ accounting and entry code. Integration is mainly through architecture include wrappers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
