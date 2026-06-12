# Research: sources/linux/arch/riscv/kernel/perf_regs.c

## Purpose
Implements perf register-mask validation and register-value extraction for RISC-V samples.

## Important APIs/Data Structures
- `perf_reg_value(struct pt_regs *regs, int idx)`.
- `perf_reg_validate(u64 mask)`.
- `perf_reg_abi(struct task_struct *task)`.
- `perf_get_regs_user(struct perf_regs *regs_user, struct pt_regs *regs)`.

## Control Flow
The value accessor bounds-checks the requested perf register index and returns the corresponding slot from `pt_regs`. Validation rejects empty masks or bits beyond `PERF_REG_RISCV_MAX`. ABI selection is compile-time based on XLEN. The user-register export path points perf at the current task’s `pt_regs` and records the ABI.

## Dependencies
Depends on perf core headers and the RISC-V perf-register enumeration matching `pt_regs` layout.

## Integration Points
Feeds perf sample collection and ptrace-like register exposure for RISC-V profiling.

## Risks
- The direct array cast from `pt_regs` to `unsigned long *` assumes the perf register index order stays synchronized with the structure layout.

## Test/Build Signals
- `WARN_ON_ONCE` on invalid indexes is the main runtime misuse signal.
