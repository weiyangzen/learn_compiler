# Research: sources/linux/include/math-emu/op-common.h

## Purpose
This header supplies the common macro implementation for the Linux/GNU soft-fp floating-point emulator. It defines the canonical unpack/pack path and the generic arithmetic, comparison, square-root, integer-conversion, and format-conversion operations that precision-specific headers such as `single.h` and `quad.h` wrap.

## Important APIs/Data Structures
- `_FP_DECL(wc, X)` declares the class, sign, exponent, and fraction limbs used by every soft-fp temporary.
- `_FP_UNPACK_CANONICAL()` and `_FP_PACK_CANONICAL()` convert between raw IEEE fields and the normalized internal representation, including zero, normal, infinity, and NaN handling.
- `_FP_ADD`, `_FP_SUB`, `_FP_NEG`, `_FP_MUL`, `_FP_DIV`, `_FP_SQRT`, `_FP_CMP`, and `_FP_CMP_EQ` are the core operation macros.
- `_FP_TO_INT`, `_FP_TO_INT_ROUND`, `_FP_FROM_INT`, and `FP_CONV` bridge soft-fp values to integers or other floating formats.
- Helper macros such as `__FP_CLZ` and `_FP_DIV_HELP_imm` provide limb-level primitives needed by the higher-level macros.

## Control Flow
Callers usually declare temporaries through a precision wrapper, unpack raw values, perform an operation macro, and pack the canonical result. The operation macros dispatch primarily on `_FP_CLS_COMBINE(X_c, Y_c)` so special cases such as NaN propagation, infinity arithmetic, signed zero, divide-by-zero, and invalid operations are handled before normal arithmetic. Normal arithmetic delegates limb manipulation to `_FP_FRAC_*` and precision-specific meat macros, then the pack path applies rounding, overflow, underflow, denormal, and NaN canonicalization.

## Dependencies
The header depends on class constants, exception macros, rounding modes, `_FP_WORKBITS`, and word-size types from `soft-fp.h` and `asm/sfp-machine.h`. It also requires the limb operations provided by `op-1.h`, `op-2.h`, `op-4.h`, and `op-8.h`, plus format constants from precision headers.

## Integration Points
Precision headers expose public operation names by mapping `FP_ADD_S`, `FP_DIV_Q`, and similar macros to these generic implementations with the appropriate format suffix and word count. Architecture-specific `sfp-machine.h` files can override NaN policy, exception bits, multiplication/division meat, and rounding behavior, so this file is the shared algorithm layer rather than a standalone implementation.

## Risks
The code is macro-only and mutates symbolic variables by name concatenation, so misuse can silently produce hard-to-debug compile errors or wrong results. Correctness depends on exact limb width, endian, implicit-bit, and work-bit definitions. Exception behavior is only as reliable as the architecture definitions; some default exception constants are zero, so missing machine overrides can hide status reporting. Subtle corner cases include signed zero selection, signaling NaN quieting, denormal flushing, and integer overflow saturation/truncation semantics.

## Test/Build Signals
Build coverage comes from compiling architectures that use software floating point and instantiate the precision wrappers. Useful behavioral tests are IEEE-754 edge cases: NaN propagation, signaling NaN invalid exceptions, infinities, subnormals, exact signed zero results, rounding-mode differences, overflow to infinity versus max finite, underflow/inexact combinations, and conversion saturation.
