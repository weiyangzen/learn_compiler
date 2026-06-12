# Research: sources/linux/drivers/gpu/drm/xe/instructions/xe_gsc_commands.h

## Purpose
This header defines GPU Security Controller command encodings used for HECI packet submission and GSC firmware load operations.

## Important APIs/data structures
- `GSC_OPCODE` builds GSC instruction opcodes.
- `GSC_CMD_DATA_AND_LEN` encodes command data and length.
- `GSC_HECI_CMD_PKT` defines the HECI command packet.
- `GSC_FW_LOAD` and `GSC_FW_LOAD_LIMIT_VALID` define firmware load command fields.

## Control flow
There is no executable logic. GSC command emitters write these encoded dwords into command buffers consumed by the GSC engine.

## Dependencies
It includes `instructions/xe_instr_defs.h` for shared instruction header fields.

## Integration points
Xe GSC firmware loading and HECI command submission paths use these definitions when constructing GPU commands for the GSC engine.

## Risks
GSC commands interact with firmware security flows. Incorrect length or limit-valid encoding can make firmware load or HECI submission fail and may block features such as HDCP.

## Test/build signals
Build coverage is GSC command submission code. Runtime signals include successful GSC firmware load, HECI packet submission, and dependent features such as HDCP GSC communication working.
