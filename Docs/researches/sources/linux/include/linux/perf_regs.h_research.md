# Research: sources/linux/include/linux/perf_regs.h

## Purpose
Defines the generic perf register-sampling wrapper and architecture-dependent hooks for validating, reading, and reporting user register ABI data.

## Important APIs/Data Structures
`struct perf_regs` stores the sampled ABI and a `struct pt_regs *`. When `CONFIG_HAVE_PERF_REGS` is set, architecture definitions are included and APIs `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, and `perf_get_regs_user()` are declared. Otherwise, fallback inline functions return zero, reject nonzero masks with `-ENOSYS`, report `PERF_SAMPLE_REGS_ABI_NONE`, and fill user regs from `task_pt_regs(current)`.

## Control Flow
Perf sampling code validates requested register masks, captures user registers into `perf_regs`, and retrieves individual register values by index. The fallback path provides graceful behavior for architectures without register sampling support.

## Dependencies
Includes `linux/sched/task_stack.h` and optionally `asm/perf_regs.h`. Uses current task state, `pt_regs`, and UAPI perf ABI constants.

## Integration Points
`perf_event.h` includes this header for `PERF_SAMPLE_REGS_USER` and related sample construction. Architecture code supplies the real register index mapping.

## Risks
Fallback `perf_reg_value()` returning zero can hide unsupported access if callers skip validation. ABI and mask definitions must match architecture UAPI expectations. `perf_get_regs_user()` fallback reports current task registers rather than arbitrary task state.

## Test/Build Signals
Build with and without `CONFIG_HAVE_PERF_REGS`. Runtime perf sampling tests should request register masks, validate bad masks, and confirm ABI/value output on supported architectures.
