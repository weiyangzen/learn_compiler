# Research: sources/linux/arch/parisc/include/asm/spinlock.h

## Purpose
Architecture header that defines PARISC spinlock and rwlock operations built on PARISC ldcw semantics.

## Important APIs/Data Structures
Defined inline/local routines: `arch_spin_val_check`, `arch_spin_is_locked`, `arch_spin_lock`, `arch_spin_unlock`, `arch_spin_trylock`, `arch_read_trylock`, `arch_write_trylock`, `arch_read_lock`, `arch_write_lock`, `arch_read_unlock`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_LIGHTWEIGHT_SPINLOCK_CHECK`.

## Dependencies
Direct include dependencies: `asm/barrier.h`, `asm/ldcw.h`, `asm/processor.h`, `asm/spinlock_types.h`. Behavior/layout depends on config guards such as `CONFIG_LIGHTWEIGHT_SPINLOCK_CHECK`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_LIGHTWEIGHT_SPINLOCK_CHECK` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
