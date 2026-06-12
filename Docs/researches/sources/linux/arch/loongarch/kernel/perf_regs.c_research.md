# Research: sources/linux/arch/loongarch/kernel/perf_regs.c

## Purpose
Defines the perf register ABI for LoongArch samples and provides helpers to validate register masks and extract register values from `pt_regs`.

## Important APIs/data structures
- `perf_reg_abi()` chooses between 32-bit and 64-bit sample ABI encoding.
- `perf_reg_validate()` verifies userspace register masks against `PERF_REG_LOONGARCH_MAX`.
- `perf_reg_value()` maps perf register indices to `pt_regs`, treating `PERF_REG_LOONGARCH_PC` specially.
- `perf_get_regs_user()` seeds a `struct perf_regs` snapshot for current userspace context.

## Control flow
- On 64-bit kernels, ABI selection checks `TIF_32BIT_REGS` per task.
- Validation rejects empty masks and any bit above the architecture-defined max register.
- Register extraction returns `csr_era` for the program counter and general registers otherwise.

## Dependencies
- Perf core ABI definitions and LoongArch `pt_regs`.
- Sampling paths in `perf_event.c` and generic perf userspace sample generation.

## Integration points
- Ensures userspace sees consistent register numbering and ABI width in perf samples.
- Couples to ptrace/register layout expectations by reading directly from `pt_regs`.

## Risks
- Any future expansion of LoongArch perf register enums must update the validation mask and extraction logic.
- `perf_get_regs_user()` always points at `current` task regs, so callers must already be in the right context.

## Test/build signals
- Small helper file with no init hooks; functional validation comes from `perf record --user-regs` style sampling and unwinder consumers.
