# Research: sources/linux/drivers/gpu/drm/xe/instructions/xe_gfxpipe_commands.h

## Purpose
This header defines graphics pipeline command encodings for common, single-dword, 3D, and compute command categories.

## Important APIs/data structures
- Pipeline and subtype macros include `GFXPIPE_PIPELINE`, `PIPELINE_COMMON`, `PIPELINE_SINGLE_DW`, `PIPELINE_COMPUTE`, and `PIPELINE_3D`.
- `GFXPIPE_OPCODE`, `GFXPIPE_SUBOPCODE`, `GFXPIPE_MATCH_MASK`, and command-construction macros build command headers.
- Defined commands include `STATE_BASE_ADDRESS`, `STATE_SIP`, `GPGPU_CSR_BASE_ADDRESS`, `STATE_COMPUTE_MODE`, `CMD_3DSTATE_BTD`, `STATE_SYSTEM_MEM_FENCE_ADDRESS`, `STATE_CONTEXT_DATA_BASE_ADDRESS`, and `CMD_3DSTATE_VF_STATISTICS`.
- Field masks define specific command bits such as memory-object control, address fields, and enable/disable flags.

## Control flow
There is no executable code. GPU command emitters select a command macro, OR in length and field bits, then write the resulting dwords into a batch or ring buffer.

## Dependencies
It includes `instructions/xe_instr_defs.h` for command type and length encodings.

## Integration points
Render, compute, context-state, and workarounds code use these macros to program GPU state through command buffers.

## Risks
Graphics pipeline commands are tightly specified by hardware generation. Field masks may differ across platforms, so callers must gate usage correctly. Incorrect command length or address field encoding can corrupt the batch parser state.

## Test/build signals
Build coverage is command emission code. Runtime signals include successful render/compute batch execution, context setup, SIP programming, and no GPU hangs attributed to malformed 3D/compute commands.
