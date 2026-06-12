# Research: sources/linux/arch/mips/include/asm/fpu.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It defines architectural state-management rules used by exception, signal, and emulation code.

## Important APIs/Data Structures
Key structs include `struct task_struct`. Notable enums include `enum specifies`, `enum fpu_mode`. Important unions include `union fpureg`. Inline helpers include `__enable_fpu()`, `__is_fpu_owner()`, `is_fpu_owner()`, `__own_fpu()`, `own_fpu_inatomic()`, `own_fpu()`, `lose_fpu_inatomic()`, `lose_fpu()`. The macro surface is anchored by `FPU_FR_MASK`, `clear_fpu_owner`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `__enable_fpu()`, `__is_fpu_owner()`, `is_fpu_owner()`, `__own_fpu()`, `own_fpu_inatomic()`, `own_fpu()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/sched.h`, `linux/sched/task_stack.h`, `linux/ptrace.h`, `linux/thread_info.h`, `linux/bitops.h`, `asm/mipsregs.h`, `asm/cpu.h`, `asm/cpu-features.h`, `asm/fpu_emulator.h`, `asm/hazards.h`. Compile-time variation is controlled by `CONFIG_MIPS_MT_FPAFF`, `CONFIG_MIPS_FP_SUPPORT`, `CONFIG_CPU_MIPSR2`, `CONFIG_CPU_MIPSR5`, `CONFIG_CPU_MIPSR6`, `CONFIG_64BIT`.

## Integration Points
Trap handlers, signal paths, ptrace, and instruction emulation depend on this header for architectural decoding and state layout.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 343 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
