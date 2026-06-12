# Research: sources/linux/arch/mips/kernel/perf_regs.c

## Purpose
This file provides the MIPS implementation of perf register sampling metadata. It tells perf which register ABI applies to a sampled task, validates requested register masks, and extracts individual register values from `struct pt_regs`.

## Important APIs/data structures
- `perf_reg_abi(struct task_struct *tsk)`: selects `PERF_SAMPLE_REGS_ABI_32` or `PERF_SAMPLE_REGS_ABI_64`.
- `perf_reg_validate(u64 mask)`: rejects empty masks and bits beyond `PERF_REG_MIPS_MAX`.
- `perf_reg_value(struct pt_regs *regs, int idx)`: returns PC or a selected GPR from trap state.
- `perf_get_regs_user(struct perf_regs *regs_user, struct pt_regs *regs)`: fills perf’s sampled-register container.

## Control flow
The logic is straightforward. Perf asks for the ABI, this file checks task flags on 64-bit kernels to detect 32-bit register views, validates the user mask, and maps register indices onto `pt_regs` fields. `perf_get_regs_user()` binds the current task’s trap-frame pointer and ABI into the perf-side wrapper used during sampling.

## Dependencies
The file depends on `<linux/perf_event.h>` and the MIPS `pt_regs` layout from `<asm/ptrace.h>`. On 64-bit builds it also depends on `TIF_32BIT_REGS` accurately reflecting the task ABI.

## Integration points
This code is called by the generic perf sampling path when users request `PERF_SAMPLE_REGS_USER`. It bridges generic perf register numbering to the MIPS trap-frame representation.

## Risks
The code only exposes a subset of registers, so any mismatch between perf’s MIPS register enum and `pt_regs` layout would corrupt samples. Sign extension is intentional for 32-bit values; changing that behavior would break user-space expectations on mixed-width systems.

## Test/build signals
Build success requires the perf headers and MIPS ptrace definitions to stay aligned. Runtime signals are correct `perf record/report` register dumps for both native-width and compat tasks, plus rejection of invalid register masks with `-EINVAL`.
