# Research: sources/linux/arch/parisc/math-emu/sgl_float.h

## Purpose
Defines the macro-level data-path for single-precision floating-point emulation on PA-RISC, including field access, normalization, shifts, arithmetic primitives, NaN construction, denormal handling, and extended-precision helpers.

## Important APIs/Data Structures
Field accessors and mutators: `Sgl_sign`, `Sgl_exponent`, `Sgl_mantissa`, `Sgl_set_exponent`, `Sgl_set_mantissa`, `Sgl_set_sign`.
Classification helpers: `Sgl_iszero*`, `Sgl_isnan`, `Sgl_isinfinity`, `Sgl_isone_signaling`, `Sgl_isnotzero_*`.
Arithmetic/normalization helpers: `Sgl_addition`, `Sgl_subtract`, `Sgl_normalize`, `Sgl_denormalize`, `Sgl_right_align`, plus extended helpers prefixed `Sglext_`.
Data is represented as raw 32-bit words and paired extension words rather than C structs with methods.

## Control Flow
This header is entirely macro-based. Higher-level arithmetic files expand these helpers inline to decode operands, align significands, propagate carries, normalize results, construct NaNs or infinities, and manage guard/sticky information during rounding.
The latter part of the file adds "extended" two-word helpers so single-precision operations can temporarily carry more precision during intermediate steps such as fused arithmetic or denormal processing.

## Dependencies
It assumes many lower-level macros and constants exist from the shared floating-point headers, including field deposit/extract primitives and constants such as `SGL_INFINITY_EXPONENT`, `SGL_BIAS`, and bit-test macros.
It also uses shift helpers from [hppa.h](/home/sansha-2/Github/learn_compiler/sources/linux/arch/parisc/math-emu/hppa.h).

## Integration Points
Every single-precision arithmetic implementation in this subset depends on this header. It is effectively the private instruction set for the software FPU’s single-format code.

## Risks
Because almost all behavior is encoded as macros, debugging is difficult and accidental side effects are possible if callers pass expressions rather than simple lvalues. The header also concentrates many implicit invariants about bit layout and hidden-bit placement; a mistake here would affect the entire single-precision emulation stack.

## Test/Build Signals
Build signal: all single-precision math-emulation files compile and inline these helpers successfully.
Behavioral signals: cross-operation consistency in NaN propagation, signed-zero rules, normalization, denormal handling, and rounding across add/sub/mul/div/sqrt/remainder/fused paths.
