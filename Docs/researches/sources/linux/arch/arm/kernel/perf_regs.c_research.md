# Research: sources/linux/arch/arm/kernel/perf_regs.c

## Purpose
This file defines how perf exposes ARM register state for sampled events.

## Important APIs/data structures
- `perf_reg_value(struct pt_regs *regs, int idx)`: returns one ARM register value by perf register index.
- `perf_reg_validate(u64 mask)`: validates a requested register mask.
- `perf_reg_abi(struct task_struct *task)`: reports the ARM perf register ABI.
- `perf_get_regs_user(struct perf_regs *regs_user, struct pt_regs *regs)`: attaches the current task’s saved pt_regs to perf’s view.

## Control flow
The logic is intentionally small. `perf_reg_value()` bounds-checks the requested index and reads `regs->uregs[idx]`. `perf_reg_validate()` rejects empty masks and any bits above `PERF_REG_ARM_MAX`. `perf_get_regs_user()` points perf at the current task’s saved register frame and tags it as `PERF_SAMPLE_REGS_ABI_32`.

## Dependencies
- Perf core types from `<linux/perf_event.h>`.
- ARM ptrace/register layout from `<asm/perf_regs.h>` and `<asm/ptrace.h>`.
- Current task stack register frame access from `<linux/sched/task_stack.h>`.

## Integration points
- Used when perf users request sampled register capture on ARM.
- Must stay aligned with the ARM perf register numbering ABI.

## Risks
- Any mismatch between perf register indices and `pt_regs` layout would corrupt sampled data.
- The code assumes the 32-bit ARM register ABI.

## Test/build signals
- Validation comes from perf register sampling and mask validation behavior.
- `WARN_ON_ONCE` in `perf_reg_value()` is the main debug signal for invalid internal index use.
