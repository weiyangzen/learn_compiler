# Research: sources/linux/arch/sh/kernel/irq_32.c

## Purpose
SHcompact 32-bit irqflags primitives exported for callers that need architecture-local save/restore semantics.

## Important APIs/Data Structures
- Key functions: `arch_local_irq_restore()`, `arch_local_save_flags()`
- Exported symbols: `arch_local_irq_restore`, `arch_local_save_flags`

## Control Flow
arch_local_irq_restore() restores interrupt state from saved flags, while arch_local_save_flags() snapshots the current state.

## Dependencies
- Included headers indicate dependencies on `linux/irqflags.h`, `linux/module.h`.

## Integration Points
These symbols back common low-level locking and tracing paths and are exported so modular code can use the same arch semantics.

## Risks
irqflags helpers are tiny but globally sensitive. A mistake changes interrupt masking semantics for the entire architecture.

## Test/Build Signals
- Build signals are the two exported symbols. Runtime signals are correct lock and interrupt nesting behavior throughout the kernel.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.
