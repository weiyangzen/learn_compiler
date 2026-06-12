# Research: sources/linux/arch/x86/math-emu/control_w.h

## Purpose
Defines symbolic bit masks and mode constants for the x87 control word as used by the software FPU emulator.

## Important APIs/Data Structures
Important constants include `CW_RC`, `CW_PC`, the individual exception mask bits such as `CW_Invalid` and `CW_ZeroDiv`, the rounding modes `RC_RND/RC_DOWN/RC_UP/RC_CHOP`, and precision-control values `PR_24_BITS/PR_53_BITS/PR_64_BITS`. `FULL_PRECISION` packages the emulator's "all exceptions masked, round-to-nearest, 64-bit precision" mode.

## Control Flow
There is no executable logic. The header feeds policy decisions elsewhere: arithmetic paths test masks, switch rounding behavior, and request particular precision modes through these constants.

## Dependencies
The header is self-contained apart from the assembler/C dual-use `_Const_` macro pattern. It is consumed by both C and assembly files in `math-emu`.

## Integration Points
This header is central to the emulator's contract with x87 semantics. Files like `errors.c`, `fpu_trig.c`, `load_store.c`, and `poly_2xm1.c` all use these constants to choose rounding, masking, and exception behavior.

## Risks
Bit definitions must match the actual x87 control-word layout exactly. A single wrong mask would distort exception delivery or rounding semantics across the entire emulator.

## Test/Build Signals
No tests exist locally. The build signal is broad inclusion across the subsystem; mismatches would show up as behavioral differences rather than compile errors.
