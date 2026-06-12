# Research: sources/linux/arch/mips/include/asm/dsemul.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It defines architectural state-management rules used by exception, signal, and emulation code.

## Important APIs/Data Structures
Key structs include `struct mm_struct`, `struct pt_regs`, `struct task_struct`. Inline helpers include `do_dsemulret()`, `dsemul_thread_cleanup()`, `dsemul_thread_rollback()`, `dsemul_mm_cleanup()`. The macro surface is anchored by `BREAK_MATH`, `BD_EMUFRAME_NONE`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `do_dsemulret()`, `dsemul_thread_cleanup()`, `dsemul_thread_rollback()`, `dsemul_mm_cleanup()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `asm/break.h`, `asm/inst.h`. Compile-time variation is controlled by `CONFIG_MIPS_FP_SUPPORT`.

## Integration Points
Trap handlers, signal paths, ptrace, and instruction emulation depend on this header for architectural decoding and state layout.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 115 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
