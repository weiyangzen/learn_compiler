# Research: sources/linux/arch/arm/nwfpe/fpopcode.c

## Purpose
This file provides the canonical embedded floating-point constant tables used by the FPA11 opcode decoders for single, double, and optional extended formats.

## Important APIs/Data Structures
- `float32Constant[]`, `float64Constant[]`, and optional `floatx80Constant[]` map the small constant indices encoded in FPA instructions to concrete numeric values.
- Constants cover values like 0.0, 1.0, 2.0, 3.0, 4.0, 5.0, 0.5, and 10.0.

## Control Flow
- No runtime control flow exists here; the arrays are looked up by inline helpers such as `getSingleConstant()` defined in the header.

## Dependencies
- Depends on type definitions from `fpa11.h`, `softfloat.h`, and helper declarations in `fpopcode.h`.
- Extended constants are compiled only with `CONFIG_FPE_NWFPE_XP`.

## Integration Points
- Consumed by arithmetic and comparison code in `single_cpdo.c`, `double_cpdo.c`, `extended_cpdo.c`, and `fpa11_cprt.c` through header-level accessor helpers.

## Risks
- Although simple, these constants define architectural semantics for immediate operands; changing them would break instruction compatibility.
- Endianness/layout for `floatx80` constants must remain consistent with SoftFloat’s representation.

## Test/Build Signals
- Build signal is successful compilation and linkage of constant references.
- Runtime validation is correct handling of constant-operand FPA instructions.
- No local tests are present.

