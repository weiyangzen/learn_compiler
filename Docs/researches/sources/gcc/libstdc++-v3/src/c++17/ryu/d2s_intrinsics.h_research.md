# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/d2s_intrinsics.h

## Purpose
Supplies the low-level arithmetic primitives that the Ryu `double` converter uses to avoid slow generic 128-bit operations where possible. It abstracts over native `__int128`, MSVC x64 intrinsics, and fully portable fallback code.

## Important APIs/Data Structures
- Feature-selection macros: `HAS_UINT128`, `HAS_64_BIT_INTRINSICS`, `RYU_32_BIT_PLATFORM`.
- Multiplication helpers: `umul128`, `shiftright128`, `umulh`.
- Constant-division helpers: `div5`, `div10`, `div100`, `div1e8`, `div1e9`, `mod1e9`.
- Divisibility helpers: `pow5Factor`, `multipleOfPowerOf5`, `multipleOfPowerOf2`.
- Scaling helpers: `mulShift64`, `mulShiftAll64`.

## Control Flow
The header first chooses an arithmetic backend from compile-time macros. It then defines common helpers for division-by-constant and power-of-five tests. The final section implements `mulShift64` and `mulShiftAll64` in three variants: native `uint128_t`, x64 intrinsics, and portable limb arithmetic. Callers use the same API regardless of backend.

## Dependencies
- Depends on compiler feature macros and, on MSVC/x64, intrinsic availability.
- Interacts with the power-of-five tables from Ryu table headers.
- Uses `uint128_t` when native or libstdc++ fallback 128-bit support is available.

## Integration Points
`d2s.c` is the main consumer. The helper interfaces are intentionally shaped around Ryu’s rescaling step, where a 64-bit significand is multiplied by a split 128-bit cached power and shifted into a rounded decimal interval.

## Risks
- Backend-specific code paths can diverge semantically if one is updated without the others.
- Several assertions encode non-obvious shift-range assumptions.
- The 32-bit division shortcuts are correctness-critical and platform-sensitive.

## Test/Build Signals
- `RYU_ONLY_64_BIT_OPS` disables the native/intrinsic fast paths.
- `RYU_32_BIT_PLATFORM` switches division helpers to multiplication-based implementations.
- Assertions document expected shift bounds and non-zero divisibility preconditions.
