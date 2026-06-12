# Research: sources/linux/arch/arc/include/asm/spinlock.h

## Purpose
Implements ARC spinlock and rwlock primitives using either LL/SC sequences or older exchange-based fallbacks.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
All code is inline. `CONFIG_ARC_HAS_LLSC` selects lock algorithms, and each operation surrounds the atomic sequence with barriers tuned to ARC memory-ordering constraints.

## Dependencies
- Includes: <asm/spinlock_types.h>, <asm/processor.h>, <asm/barrier.h>

## Integration Points
Feeds the generic Linux locking layer through the `arch_*lock*` hooks. The same primitives back ARC atomic-operation fallbacks in SMP code.

## Risks
Memory barriers are architecture-critical here. Incorrect sequencing can produce data races that compile cleanly and only appear under contention or weak-order conditions.

## Test/Build Signals
Validated by lock-heavy kernel paths, lockdep-style stress, and SMP boot/runtime. Fallback code matters on older ARC cores without LL/SC.
