# Research: sources/linux/arch/parisc/include/asm/spinlock_types.h

## Purpose
Declares the raw PARISC spinlock and rwlock storage layout and unlocked initializers.

## Important APIs/Data Structures
Important macros/constants: `SPINLOCK_BREAK_INSN`.

## Control Flow
Static data layout only; the operational locking code in `spinlock.h` consumes the exact array shape and magic unlock value.

## Dependencies
Behavior/layout depends on config guards such as `__ASSEMBLER__`.

## Integration Points
Foundation type layer for all architecture spinlock operations and generic lock wrappers.

## Risks
Changing the layout or unlock encoding breaks every lock primitive above it.

## Test/Build Signals
Signals are successful lock-heavy kernel builds and stable SMP/interrupt behavior at runtime.
