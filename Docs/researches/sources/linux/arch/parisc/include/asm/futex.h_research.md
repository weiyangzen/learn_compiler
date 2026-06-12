# Research: sources/linux/arch/parisc/include/asm/futex.h

## Purpose
Architecture header that defines PARISC futex atomic operation support and fault-aware user access helpers.

## Important APIs/Data Structures
Defined inline/local routines: `_futex_hash_index`, `_futex_spin_lock_irqsave`, `_futex_spin_unlock_irqrestore`, `arch_futex_atomic_op_inuser`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Direct include dependencies: `linux/futex.h`, `linux/uaccess.h`, `asm/atomic.h`, `asm/errno.h`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
