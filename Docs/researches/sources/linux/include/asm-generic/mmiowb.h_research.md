# Research: sources/linux/include/asm-generic/mmiowb.h

## Purpose
Implements generic MMIO write-barrier state handling used by spinlock-protected MMIO sequences.

## Important APIs/Data Structures
- Inline functions: `__mmiowb_state`, `mmiowb_spin_lock`, `mmiowb_spin_unlock`.
- Macros and aliases: `__mmiowb_state()`, `__mmiowb_state()`, `mmiowb_set_pending()`, `mmiowb_spin_lock()`, `mmiowb_spin_unlock()`.
- Data declarations: struct `mmiowb_state`, struct `mmiowb_state`, struct `mmiowb_state`.

## Control Flow
Callers enter through the inline helpers (`__mmiowb_state()`, `mmiowb_spin_lock()`, `mmiowb_spin_unlock()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_MMIOWB`. Architecture-provided symbols can short-circuit defaults through guards such as `arch_mmiowb_state`.

## Dependencies
- Includes: `<linux/compiler.h>`, `<asm-generic/mmiowb_types.h>`, `<asm/percpu.h>`, `<asm/smp.h>`.
- Configuration symbols: `CONFIG_MMIOWB`.

## Integration Points
It integrates with driver I/O paths where address-space ordering, endian handling, and resource lifetime must match the architecture contract. Integration is mainly through macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- I/O accessor changes can break device drivers through wrong ordering, address-space translation, endian conversion, or resource lifetime assumptions.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_MMIOWB`.
- Driver probe tests, sparse address-space checking, and boot tests on platforms using generic I/O accessors are the practical signals.
