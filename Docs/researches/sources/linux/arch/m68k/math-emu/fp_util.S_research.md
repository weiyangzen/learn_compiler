# Research: sources/linux/arch/m68k/math-emu/fp_util.S

## Purpose
This file is the utility backbone of the m68k floating-point emulator. It provides operand-format conversion routines, normalization logic for extended/single/double precision, integer conversion helpers, final rounding entry points, and the common instruction-completion/status synthesis path.

## Important APIs/Data Structures
Exported entry points include `fp_ill`, `fp_end`, `fp_conv_long2ext`, `fp_conv_single2ext`, `fp_conv_double2ext`, `fp_conv_ext2ext`, `fp_normalize_ext`, `fp_normalize_double`, `fp_normalize_single`, `fp_normalize_single_fast`, `fp_conv_ext2double`, `fp_conv_ext2single`, `fp_conv_ext2long`, `fp_conv_ext2short`, `fp_conv_ext2byte`, `fp_finalrounding_single`, `fp_finalrounding_single_fast`, `fp_finalrounding_double`, `fp_finalrounding`, `fp_finaltest`, and `fp_final`. The main data structures are the in-memory `struct fp_ext` layout and the emulated FPSR/FPCR fields inside `FPDATA`.

## Control Flow
The file begins with common exits: `fp_ill` returns an illegal-instruction outcome and `fp_end` finishes a successful emulation. Conversion routines ingest integer, single, double, or extended inputs into the internal extended format, handling zeros, subnormals, infinities, and NaNs. `fp_conv_ext2ext` and `fp_normalize_ext` normalize mantissae, optionally perform extra-precision rounding, and set exception bits for signaling NaNs or underflow. `fp_normalize_double`, `fp_normalize_single`, and `fp_normalize_single_fast` then round an already-normalized extended number down to the selected external precision, including sticky-bit handling and overflow/underflow cases. A macro-generated family converts extended values to byte/short/long integers with rounding-mode support. Finally, the `fp_finalrounding*` labels select the correct precision-specific normalizer, `fp_finaltest` derives FPSR condition codes (N/Z/Inf/NaN), and `fp_final` folds raw exception bits into accrued exception bits and checks whether any enabled exception should signal.

## Dependencies
Dependencies are `fp_emu.h` for FPSR bit access and `FPDATA` layout, plus the decode/dispatch front-end expecting these helpers to preserve or consume specific registers. Some paths also rely on user-memory put/get macros when converting to or from external formats.

## Integration Points
Every other emulator source depends on this file. `fp_scan.S` uses the source-conversion and final-rounding helpers, `fp_move.S` uses the external-format conversion routines, `fp_arith.c` and `fp_log.c` rely on normalization and finalization behavior indirectly through `fp_emu.h` macros and return-label conventions, and `fp_entry.S` ultimately returns through `fp_end`.

## Risks
This is the densest and most critical file in the subsystem. It mixes IEEE-style rounding policy, denormal handling, NaN/signaling-NaN behavior, format packing, and FPSR exception accumulation in handwritten assembly. Small mistakes can propagate everywhere because nearly all emulator paths end here. The optimized accrued-exception folding logic in `fp_final` is explicitly marked as “untested (yet)” in a comment, increasing maintenance risk.

## Test/Build Signals
Build signal: successful assembly and linkage of all exported utility symbols used across the emulator. Runtime signals include correct numeric conversions, proper condition-code updates, expected exception accumulation, and correct precision-specific rounding for move and arithmetic instructions.
