# Research: sources/linux/arch/xtensa/include/asm/spinlock_types.h

## Purpose
- Provides Xtensa's raw lock type definitions by re-exporting the generic queued spinlock and rwlock type layouts.

## Important APIs/Data Structures
- Inclusion guard and direct-include protection, plus the generic `qspinlock` and `qrwlock` type headers.

## Control Flow
- The `#error` guard enforces inclusion only through the proper Linux spinlock layering.

## Dependencies
- Depends on the generic queued-lock type headers and the expected include ordering from Linux core headers.

## Integration Points
- Consumed implicitly by the core spinlock subsystem when building Xtensa.

## Risks
- Low local complexity, but violating the include-order contract can create obscure compile failures.

## Test/Build Signals
- Build signal is clean lock-type compilation without direct-include violations.
