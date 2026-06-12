# Research: sources/linux/arch/mips/kernel/pm.c

## Purpose
This file supplies generic MIPS CPU PM notifier support for preserving CPU context across low-power transitions. It centralizes save/restore of nontrivial per-CPU architectural state such as FPU, DSP, ASID, UserLocal, and watch registers.

## Important APIs/data structures
- `struct mips_static_suspend_state mips_static_suspend_state`: storage used by PM helper macros.
- `mips_cpu_save()` and `mips_cpu_restore()`: local state preservation helpers.
- `mips_pm_notifier()`: CPU PM notifier callback.
- `mips_pm_init()`: registration hook run at `arch_initcall`.

## Control flow
During boot, `mips_pm_init()` registers `mips_pm_notifier_block` with the CPU PM core. On `CPU_PM_ENTER`, the notifier saves FPU and DSP state. On `CPU_PM_ENTER_FAILED` or `CPU_PM_EXIT`, it restores ASID, DSP state, UserLocal, and watch registers so the current task resumes with valid architectural context.

## Dependencies
The file depends on Linux CPU PM notifier support plus MIPS helpers for FPU, DSP, MMU context, and watch registers. It assumes the current task owns any live state that `lose_fpu()` and `save_dsp()` must spill.

## Integration points
It integrates with generic CPU power-management events rather than implementing suspend policy itself. Other MIPS PM code, including deeper CPS-specific paths, can rely on this notifier for the common per-CPU architectural state save/restore layer.

## Risks
The implementation is intentionally small, which means it only works if the underlying helper routines cover all relevant CPU state for the configured feature set. Missing a state component here would produce resume-only corruption that is difficult to diagnose.

## Test/build signals
The main build signal is successful linking against the MIPS PM/FPU/DSP/watch helpers. Runtime signals are clean suspend or idle transitions without lost FPU/DSP state, stale ASIDs, or broken watchpoint behavior after resume.
