# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_rap.c

## Purpose

`amdgpu_rap.c` exposes a debugfs test hook for the RAP trusted application. It lets privileged users trigger RAP L0 policy validation through PSP and prints success or detailed RAP output fields to the kernel log.

## Important APIs/data structures

- Public initializer: `amdgpu_rap_debugfs_init`.
- Debugfs write handler: `amdgpu_rap_debugfs_write`.
- File operations: `amdgpu_rap_debugfs_ops`.
- RAP shared data types used for failure reporting: `struct ta_rap_shared_memory` and `struct ta_rap_cmd_output_data`.
- PSP invoke API: `psp_rap_invoke`.

## Control flow

Initialization checks `adev->psp.rap_context.context.initialized` and creates a write-only `rap_test` debugfs file under the primary DRM minor root if RAP is available. The write handler accepts exactly two bytes at offset zero, parses an opcode, resumes the runtime-PM device, disables GFXOFF so RAP can access the graphics core, and dispatches supported opcode `2` to `psp_rap_invoke`.

For opcode `2`, success requires both a zero return and `TA_RAP_STATUS__SUCCESS`. Failure reads the RAP shared buffer and logs fields such as last subsection, total validations, valid count, last validation address/value, and expected value. Unsupported opcodes log a message. The handler then re-enables GFXOFF, drops the runtime-PM reference, and returns the original write size.

## Dependencies

- Debugfs and Linux runtime PM.
- AMDGPU PSP RAP context and `psp_rap_invoke`.
- AMDGPU graphics power control via `amdgpu_gfx_off_ctrl`.
- RAP TA interface definitions from `ta_rap_if.h` through PSP headers.

## Integration points

- Creates `/sys/kernel/debug/dri/<N>/rap_test` when RAP TA initialization succeeded.
- Uses PSP-managed RAP shared memory allocated and owned by the PSP RAP initialization path.
- Coordinates with power management to ensure the device and graphics core are awake during validation.

## Risks

- The handler only accepts writes of size two, matching an opcode plus newline pattern; other write shapes return `-EINVAL`.
- GFXOFF must be restored after all paths; current flow restores it after the switch, but early runtime-PM failures skip GFXOFF changes correctly.
- Failure reporting assumes the RAP shared buffer is present when RAP context is initialized.
- The debugfs operation is privileged and test-oriented; it logs details rather than returning structured output to userspace.

## Test/build signals

- Build requires debugfs headers, runtime PM, and RAP TA definitions.
- Runtime signal is the presence of `rap_test` only when RAP TA is initialized.
- Validation consists of writing `2` to the file and checking kernel logs for success or detailed RAP validation output; unsupported opcodes should log the unsupported message.
