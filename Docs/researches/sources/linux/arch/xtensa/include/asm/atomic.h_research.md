# Research: sources/linux/arch/xtensa/include/asm/atomic.h

## Purpose
Implements Xtensa atomic operation APIs and fallback strategies around architecture synchronization instructions.

## Important APIs/Data Structures
- Important macros/constants include `_XTENSA_ATOMIC_H`, `arch_atomic_read`, `arch_atomic_set`, `ATOMIC_OP`, `ATOMIC_OP_RETURN`, `ATOMIC_FETCH_OP`, `ATOMIC_OPS`, `arch_atomic_add_return`.

## Control Flow
- Control flow is configuration-driven; Kconfig reads this file top to bottom and exposes menus, symbols, defaults, and dependencies based on the nested directives.
- The implementation also relies on macro-style helpers such as `READ_ONCE`, `WRITE_ONCE`, `ATOMIC_OP`, `ATOMIC_OP_RETURN`, `ATOMIC_FETCH_OP`, `ATOMIC_OPS`, which indicates interaction with common low-level infrastructure.

## Dependencies
- Direct header dependencies: `linux/stringify.h`, `linux/types.h`, `asm/processor.h`, `asm/cmpxchg.h`, `asm/barrier.h`.

## Integration Points
- Architecture integration is visible through `asm/` headers, which bind this file to low-level ABI contracts such as page tables, traps, atomics, cache handling, or boot entry rules.

## Risks
- Concurrency and interrupt-context assumptions matter here; ordering bugs are likely to surface only under SMP or interrupt load.

## Test/Build Signals
- Build success depends on the included headers resolving cleanly: `linux/stringify.h`, `linux/types.h`, `asm/processor.h`, `asm/cmpxchg.h`, `asm/barrier.h`.
- Compile-time behavior is steered by local macros such as `_XTENSA_ATOMIC_H`, `arch_atomic_read`, `arch_atomic_set`, `ATOMIC_OP`, `ATOMIC_OP_RETURN`.
