# Research: sources/linux/arch/mips/include/asm/idle.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Key structs include `struct cpuidle_device`, `struct cpuidle_driver`. Exported entry points include `r4k_wait()`, `r4k_wait_irqoff()`, `using_skipover_handler()`, `check_wait()`, `mips_cpuidle_wait_enter()`. The macro surface is anchored by `MIPS_CPUIDLE_WAIT_STATE`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `using_skipover_handler()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/cpuidle.h`, `linux/linkage.h`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong.

## Test/Build Signals
The header is 31 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.
