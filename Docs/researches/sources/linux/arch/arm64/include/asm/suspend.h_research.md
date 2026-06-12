# Research: sources/linux/arch/arm64/include/asm/suspend.h

## Purpose
This header defines the saved CPU-state layouts and suspend/hibernate entry points used by arm64 CPU suspend and hibernation code.

## Important APIs/data structures
Key constants are `NR_CTX_REGS` and `NR_CALLEE_SAVED_REGS`. The important structures are `struct cpu_suspend_ctx` and `struct sleep_stack_data`. Exported functions include `cpu_suspend()`, `cpu_resume()`, `__cpu_suspend_enter()`, `__cpu_suspend_exit()`, `_cpu_resume()`, `swsusp_arch_suspend()`, `swsusp_arch_resume()`, `arch_hibernation_header_save()`, `arch_hibernation_header_restore()`, and `hibernate_resume_nonboot_cpu_disable()`. It also exposes the global `sleep_save_stash`.

## Control flow
The header documents a two-phase suspend model. Caller-allocated `sleep_stack_data` survives across suspend because the caller’s stack frame disappears before resume. `cpu_suspend_ctx` must stay synchronized with `cpu_do_{suspend,resume}` assembly in `proc.S`, and the callee-saved register layout must stay synchronized with `__cpu_suspend_enter()` / `cpu_resume()`.

## Dependencies
It depends on 64-bit integer types and on low-level assembly implementations declared in `asm/proc-fns.h`.

## Integration points
Power management, system suspend, CPU idle state save/restore, and hibernation code use this header. The save-structure layout is shared directly with assembly.

## Risks
This is a high-risk layout contract. `struct cpu_suspend_ctx` has an explicit 16-byte alignment requirement, and both structures must match assembly code exactly. Any drift can make suspend/resume fail only after state has already been partially saved.

## Test/build signals
The `__aligned(16)` attribute is the primary local structural signal. Broader validation comes from working suspend, resume, swsusp, and hibernation restore paths on real hardware.
