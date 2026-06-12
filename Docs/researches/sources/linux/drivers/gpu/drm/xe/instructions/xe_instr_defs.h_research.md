# Research: sources/linux/drivers/gpu/drm/xe/instructions/xe_instr_defs.h

## Purpose
This header defines common Xe GPU instruction bit fields used by more specific command headers.

## Important APIs/data structures
- `XE_INSTR_CMD_TYPE` encodes the top-level command type.
- Command type constants include `XE_INSTR_MI`, `XE_INSTR_GSC`, `XE_INSTR_VIDEOPIPE`, `XE_INSTR_GFXPIPE`, and `XE_INSTR_GFX_STATE`.
- `XE_INSTR_LEN_MASK` and `XE_INSTR_NUM_DW(x)` define command length encoding.

## Control flow
There is no executable code. Other instruction headers compose these macros into concrete command headers.

## Dependencies
It includes `regs/xe_reg_defs.h` for bitfield construction helpers.

## Integration points
MI, GSC, MFX, graphics pipeline, graphics state, and ALU command headers all depend on these shared instruction encodings.

## Risks
This is a foundational command-header ABI. Changing a type or length macro can corrupt every command family that includes it. Length values are usually hardware dword counts with command-specific conventions.

## Test/build signals
Build signal is broad command-emitter compilation. Runtime signals are GPU batches being accepted by command parsers across MI, graphics, media, and GSC engines.
