# Research: sources/linux/arch/mips/loongson64/sleeper.S

## Purpose
- Provides the assembly suspend trampoline used for LEFI firmware sleep and resume on Loongson64.

## Important APIs/Data Structures
- `LEAF(loongson_lefi_sleep)` saves CPU state with `SUSPEND_SAVE`, calls the firmware suspend routine passed in `a0`, then resumes through a local `wake` label.
- `smp_slave_setup` and `RESUME_RESTORE_REGS_RETURN` reinitialize CPU state and return to the caller after firmware wakeup.

## Control Flow
- The routine saves registers, passes the wake label and current stack pointer to firmware, and after firmware returns replays the standard resume path before returning to C.

## Dependencies
- Depends on MIPS PM assembly macros and on firmware honoring the calling convention expected by `loongson64/pm.c`.

## Integration Points
- Called directly from `lefi_pm_enter()` as the lowest-level bridge between Linux and firmware suspend/resume.

## Risks
- Any register-save mismatch or firmware ABI drift here will surface as resume crashes with little diagnostic visibility.

## Test/Build Signals
- Validated only by successful suspend/resume cycles, ideally across multiple CPUs because the wake path also invokes SMP slave setup.
