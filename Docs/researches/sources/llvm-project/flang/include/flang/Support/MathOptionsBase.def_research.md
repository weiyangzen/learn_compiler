# Research: sources/llvm-project/flang/include/flang/Support/MathOptionsBase.def

## Purpose
Provides the macro database for math optimization options used by `MathOptionsBase`.

## Important APIs/Data Structures
Defines `ENUM_MATHOPT` entries for FP contraction, no-infinities, no-NaNs, approximate functions, no signed zeros, associative math, and reciprocal math. Each entry records type, bit width, and default.

## Control Flow
The file emits code only when included with `ENUM_MATHOPT` defined. It supports generating storage, accessors, and default initialization.

## Dependencies
No direct includes. It requires an includer macro contract.

## Integration Points
Included by `MathOptionsBase.h`, and its option names are consumed by frontend/lowering pass configuration that maps math policy to MLIR/LLVM fast-math flags and function attributes.

## Risks
The bit widths are one bit for all current options; future non-boolean math policies would need a new entry shape. Option defaults influence generated-code semantics.

## Test/Build Signals
Build failure occurs when included without `ENUM_MATHOPT`. Tests should verify math flags propagate from frontend options to lowering/codegen behavior.
