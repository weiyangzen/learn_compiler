# Research: sources/linux/arch/parisc/include/asm/atomic.h

## Purpose
Architecture header that defines PARISC atomic operation primitives for integers and 64-bit counters.

## Important APIs/Data Structures
Defined inline/local routines: `arch_atomic_set`, `arch_atomic_read`, `arch_atomic64_set`, `arch_atomic64_read`. Important macros/constants: `ATOMIC_HASH_SIZE`, `ATOMIC_HASH`, `arch_atomic_set_release`, `ATOMIC_OP`, `ATOMIC_OP_RETURN`, `ATOMIC_FETCH_OP`, `ATOMIC_OPS`, `arch_atomic_add_return`, `arch_atomic_sub_return`, `arch_atomic_fetch_add`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_SMP`, `CONFIG_64BIT`.

## Dependencies
Direct include dependencies: `linux/types.h`, `asm/cmpxchg.h`, `asm/barrier.h`, `asm/spinlock.h`, `asm/cache.h`. Behavior/layout depends on config guards such as `CONFIG_SMP`, `CONFIG_64BIT`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `CONFIG_SMP`, `CONFIG_64BIT` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
