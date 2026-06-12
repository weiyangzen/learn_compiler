# Research: sources/linux/drivers/gpu/drm/xe/instructions/xe_gfx_state_commands.h

## Purpose
This header defines base encodings for graphics state commands used by Xe command emitters.

## Important APIs/data structures
- `GFX_STATE_OPCODE` extracts or sets the graphics state opcode field.
- `GFX_STATE_CMD(opcode)` builds a graphics-state command header.
- `STATE_WRITE_INLINE` defines the inline state-write command.

## Control flow
There is no runtime logic. Batch emitters use these macros while constructing GPU command buffers.

## Dependencies
It includes `instructions/xe_instr_defs.h` for command type and length helpers.

## Integration points
Graphics pipeline and state setup code uses these definitions when emitting state commands into rings or batch buffers.

## Risks
Command header fields must match hardware documentation. A wrong opcode macro can shift the command into another command type or corrupt length decoding.

## Test/build signals
Build signal is command emitter compilation. Runtime signals are successful execution of batches that include inline state writes and no GPU parser errors for graphics-state commands.
