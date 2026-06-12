# Research: sources/linux/arch/mips/include/asm/local.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Inline helpers include `local_add_return()`, `local_sub_return()`, `local_cmpxchg()`, `local_try_cmpxchg()`, `local_add_unless()`. The macro surface is anchored by `_ARCH_MIPS_LOCAL_H`, `LOCAL_INIT`, `local_read`, `local_set`, `local_add`, `local_sub`, `local_inc`, `local_dec`, `local_xchg`, `local_inc_not_zero`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `local_add_return()`, `local_sub_return()`, `local_cmpxchg()`, `local_try_cmpxchg()`, `local_add_unless()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/percpu.h`, `linux/bitops.h`, `linux/atomic.h`, `asm/asm.h`, `asm/cmpxchg.h`, `asm/compiler.h`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong.

## Test/Build Signals
The header is 189 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.
