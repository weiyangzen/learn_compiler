# Research: sources/llvm-project/libc/src/__support/FPUtil/rounding_mode.h

## Purpose
Supplies freestanding rounding-mode probes that infer the active floating point rounding mode without directly calling `fegetround`, while providing constexpr defaults.

## Important APIs/Data Structures
The public APIs are `fenv_is_round_up`, `fenv_is_round_down`, `fenv_is_round_to_nearest`, `fenv_is_round_to_zero`, and `quick_get_round`. The `generic` namespace contains runtime probe implementations based on volatile float expressions.

## Control Flow
Runtime probes perform carefully chosen float additions/subtractions whose results differ by rounding mode. Public wrappers return compile-time defaults during constant evaluation and call the generic probes otherwise.

## Dependencies
It depends on fenv macros, `cpp::is_constant_evaluated`, inline attributes, and config macros.

## Integration Points
Math code that needs quick rounding decisions, including the x86 float80 sqrt path, can use these helpers without depending on full fenv implementation.

## Risks
The probes assume floating point expressions are evaluated with the active runtime rounding mode and are not optimized into mode-independent constants; volatile operands mitigate this. Non-IEEE targets or compiler transformations could break detection. Constexpr always reports FE_TONEAREST semantics.

## Test/Build Signals
Tests should set each FE_* rounding mode and verify every predicate plus `quick_get_round`. Optimized builds are important because this file is sensitive to constant folding and floating point contraction assumptions.
