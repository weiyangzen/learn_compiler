# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_eu_stall_regs.h

## Purpose
This header defines registers for execution-unit stall sampling/reporting on Xe HPC-style platforms.

## Important APIs/data structures
- `XEHPC_EUSTALL_BASE` and related base fields define buffer address, Xe-core buffer size, and sampling enable bits.
- `XEHPC_EUSTALL_REPORT` and `XEHPC_EUSTALL_REPORT1` define write/read pointer masks and overflow-drop status.
- `XEHPC_EUSTALL_CTRL`, `EUSTALL_MOCS`, and `EUSTALL_SAMPLE_RATE` define control, cache policy, and sample-rate fields.

## Control flow
There is no executable logic. Performance or debug code programs the base/control registers, then reads report pointers and overflow status to consume stall samples.

## Dependencies
It includes `regs/xe_reg_defs.h` for register and bitfield helpers.

## Integration points
GT performance monitoring or EU stall sampling code uses these definitions to configure sample buffers and inspect sampling progress.

## Risks
Pointer masks and buffer-size fields must match allocated buffer layout. Enabling sampling with wrong addresses or MOCS can produce invalid reports or memory corruption.

## Test/build signals
Build signal is inclusion by EU stall or perf code. Runtime signals include advancing report pointers, no overflow-drop under expected workloads, and sane sampled stall data.
