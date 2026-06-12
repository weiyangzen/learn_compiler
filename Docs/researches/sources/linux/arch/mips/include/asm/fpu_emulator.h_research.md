# Research: sources/linux/arch/mips/include/asm/fpu_emulator.h

## Purpose
Further private data for which no space exists in mips_fpu_struct. This should be subsumed into the mips_fpu_struct structure as. It defines architectural state-management rules used by exception, signal, and emulation code.

## Important APIs/Data Structures
Key structs include `struct mips_fpu_emulator_stats`, `struct pt_regs`, `struct mips_fpu_struct`, `struct task_struct`. Exported entry points include `fpu_emulator_cop1Handler()`, `force_fcr31_sig()`, `process_fpemu_return()`, `mask_fcr31_x()`. The macro surface is anchored by `MIPS_FPU_EMU_INC_STATS`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `mask_fcr31_x()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/sched.h`, `asm/dsemul.h`, `asm/thread_info.h`, `asm/inst.h`, `asm/local.h`, `asm/processor.h`. Compile-time variation is controlled by `CONFIG_DEBUG_FS`.

## Integration Points
Trap handlers, signal paths, ptrace, and instruction emulation depend on this header for architectural decoding and state layout.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 187 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
