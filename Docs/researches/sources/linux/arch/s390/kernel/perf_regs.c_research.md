# Research: sources/linux/arch/s390/kernel/perf_regs.c

## Purpose
This file provides s390 perf register sampling helpers. It defines how perf reads general-purpose, floating-point, PSW mask, and PC values from `pt_regs`, validates register masks, and captures user-mode register context for sampled events.

## Important APIs/data structures
- `perf_reg_value(struct pt_regs *regs, int idx)`: returns the requested register value.
- `perf_reg_validate(u64 mask)`: rejects empty or out-of-range register masks.
- `perf_reg_abi(struct task_struct *task)`: reports `PERF_SAMPLE_REGS_ABI_64`.
- `perf_get_regs_user(struct perf_regs *regs_user, struct pt_regs *regs)`: supplies perf with the first interruption frame and saves user FPU state when needed.

## Control flow
- `perf_reg_value()` first serves GPRs directly from `regs->gprs[]`, then user-only FP registers from `current->thread.ufpu.vxrs`, then special PSW mask and PC selectors, and returns zero with a warning for invalid indices.
- `perf_reg_validate()` rejects zero masks and any bit outside `PERF_REG_S390_MAX`.
- `perf_get_regs_user()` ignores the incoming `regs` pointer for the actual storage choice and instead uses `task_pt_regs(current)` so nested interrupts still sample the first interruption frame.

## Dependencies
- Perf core register-sampling ABI definitions.
- s390 `pt_regs` and FPU save helpers from `<asm/ptrace.h>` and `<asm/fpu.h>`.

## Integration points
- Used by perf sampling paths that request `PERF_SAMPLE_REGS_USER` or similar register captures on s390.
- Relies on `save_user_fpu_regs()` to synchronize lazy FPU/vector state before perf reads it.

## Risks
- FP registers are only returned for user-mode frames; kernel-mode callers silently get zero for FP indices.
- The implementation reads FP values from `current`, so it assumes the sampled task is the current task when register collection happens.
- Any future expansion of the s390 perf register ABI must update both the value switch and the validation mask.

## Test/build signals
- Build signal is successful linkage against perf core’s arch hooks.
- Runtime validation is sampling user registers for both GPR and FP masks and confirming invalid mask handling returns `-EINVAL`.
