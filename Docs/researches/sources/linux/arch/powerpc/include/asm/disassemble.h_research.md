# Research: sources/linux/arch/powerpc/include/asm/disassemble.h

## Purpose
Provides lightweight instruction-field extractors and a DSISR synthesizer for PowerPC instruction decoding.

## Important APIs/data structures
Helpers include `get_op()`, `get_xop()`, `get_sprn()`, `get_dcrn()`, `get_tmrn()`, register-field extractors (`get_rt`, `get_ra`, `get_rb`, etc.), form tests `IS_XFORM` and `IS_DSFORM`, and `make_dsisr()`.

## Control flow
Each accessor decodes a fixed bit range from a 32-bit instruction. `make_dsisr()` branches on instruction form and remaps selected instruction bits into the DSISR layout used by fault handlers.

## Dependencies
Depends only on `linux/types.h`.

## Integration points
Used by exception or emulation code that needs to decode faulting instructions or synthesize DSISR values from opcodes.

## Risks
Bitfield extraction is exacting; an incorrect mapping would misclassify traps or emulate the wrong operation. The helpers also assume classic 32-bit fixed-width PowerPC instruction encoding.

## Test/build signals
Build signals are successful inclusion by decoder/emulation code. Runtime confidence comes from accurate fault analysis and instruction emulation paths.
