# Research: sources/linux/arch/arm64/include/asm/entry-common.h

## Purpose
Holds arm64 common helpers for exception return to user mode and for deciding whether IRQ exit may reschedule.

## Important APIs/Data Structures
- Functions and entry points: `arch_exit_to_user_mode_work`, `arch_irqentry_exit_need_resched`.
- Important macros/constants: `_ASM_ARM64_ENTRY_COMMON_H`, `ARCH_EXIT_TO_USER_MODE_WORK`, `arch_exit_to_user_mode_work`, `arch_irqentry_exit_need_resched`.

## Control Flow
The exit-to-user helper checks thread-info work bits, delivers pending MTE async faults, and restores foreign FP state. The IRQ-exit helper refuses preemption if pseudo-NMI masking is active or system capabilities are not finalized yet.

## Dependencies
- Direct header dependencies: `<linux/thread_info.h>`, `<asm/cpufeature.h>`, `<asm/daifflags.h>`, `<asm/fpsimd.h>`, `<asm/mte.h>`, `<asm/stacktrace.h>`.

## Integration Points
Sits directly on the exception-entry/exit path and ties together cpufeature finalization, signal delivery, MTE, and FPSIMD state handling.

## Risks
Mistakes here affect return-to-user behavior and preemption eligibility, which can cause lost signals, stale FP state, or invalid nesting during early boot.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
