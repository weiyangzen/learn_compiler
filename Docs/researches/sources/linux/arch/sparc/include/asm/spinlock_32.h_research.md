# Research: sources/linux/arch/sparc/include/asm/spinlock_32.h

## Purpose
SPARC32 raw spinlock and rwlock implementations built directly on inline assembly and PSR/barrier primitives.

## Important APIs/Data Structures
- Key macros/constants: `arch_spin_is_locked`, `arch_read_lock`, `arch_read_unlock`, `arch_read_trylock`.
- Exported or inline entry points: `__volatile__`, `asm`, `local_irq_save`, `__arch_read_lock`, `local_irq_restore`, `__arch_read_unlock`, `__arch_read_trylock`.

## Control Flow
The lock flow is entirely inline and CPU-local: readers or writers spin on memory-resident lock words using SPARC assembly sequences, barriers bracket acquisition and release, and the macros are designed so the generic locking core can expand straight into these primitives.

## Dependencies
- Direct includes: `<asm/psr.h>`, `<asm/barrier.h>`, `<asm/processor.h> /* for cpu_relax */`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
It is the leaf implementation used by the generic Linux locking API when building for SPARC32.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC32 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
