# Research: sources/linux/drivers/accel/amdxdna/amdxdna_ctx.h

## Purpose
- Defines the AMD XDNA command and hardware-context data model shared between generic ioctl code and device-specific execution backends.

## Important APIs/Data Structures
- Command opcodes and states: `enum ert_cmd_opcode`, `enum ert_cmd_state`.
- Payload overlays: `struct amdxdna_cmd_start_npu`, `struct amdxdna_cmd_chain`, `struct amdxdna_cmd_preempt_data`, `struct amdxdna_ctx_health`.
- Core runtime structures: `struct amdxdna_cmd`, `struct amdxdna_hwctx`, `struct amdxdna_sched_job`, `struct amdxdna_drv_cmd`.
- Inline helpers extract command fields from the header and expose BO-to-job conversions.
- Public APIs cover payload lookup, error injection, scheduler cleanup, context walking, debug-BO sync, command submit or wait, and ioctl entry points.

## Control Flow
- The header does not execute logic itself, but its packed command layouts dictate how `amdxdna_ctx.c` interprets command BOs and how device-specific backends locate instruction buffers, chained commands, and preemption buffers.
- The bit masks in `AMDXDNA_CMD_*` directly drive the parsing and state-transition helpers.

## Dependencies
- Includes `amdxdna_gem.h` because scheduler jobs and hardware contexts retain BO references.
- Consumed by `amdxdna_ctx.c` and AIE2 backend code that examines or updates command state.

## Integration Points
- Bridges DRM-facing submit IOCTLs to firmware-facing command formats.
- The health-report fields are used by AIE2 query code when it exports per-context status.

## Risks
- Any drift between these structures and the actual command BO layout would corrupt command decoding without necessarily causing an immediate build failure.
- Bitfield masks encode ABI, so changing them is a user-visible contract break.

## Test/Build Signals
- Build signals: consistent use of struct layouts and macros across generic and device-specific code.
- Runtime signals: correct command parsing, chain error reporting, and per-command state transitions visible to userspace.
