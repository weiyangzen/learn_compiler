# Research: sources/linux/arch/mips/include/asm/futex.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Inline helpers include `arch_futex_atomic_op_inuser()`, `futex_atomic_cmpxchg_inatomic()`. The macro surface is anchored by `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `arch_futex_atomic_op_inuser()`, `futex_atomic_cmpxchg_inatomic()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/futex.h`, `linux/uaccess.h`, `asm/asm-eva.h`, `asm/barrier.h`, `asm/compiler.h`, `asm/errno.h`, `asm/sync.h`, `asm-generic/futex.h`. Compile-time variation is controlled by `CONFIG_WAR_R10000_LLSC`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 210 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
