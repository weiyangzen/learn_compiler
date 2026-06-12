# Research: sources/linux/arch/arm64/include/asm/insn-def.h

## Purpose
Defines a few fundamental arm64 instruction constants, most notably the fixed 32-bit instruction width and BRK encodings.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_INSN_DEF_H`, `AARCH64_INSN_SIZE`, `AARCH64_BREAK_MON`, `AARCH64_BREAK_FAULT`.

## Control Flow
Pure constant definition; other code builds encoders/decoders on top of it.

## Dependencies
- Direct header dependencies: `<asm/brk-imm.h>`.

## Integration Points
Shared by debug-monitor code and the richer instruction-encoding helpers in `insn.h`.

## Risks
A tiny constants header can still be high impact when downstream code assumes its values are architecture truth.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
