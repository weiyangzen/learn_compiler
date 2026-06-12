# Research: sources/llvm-project/libc/src/__support/detailed_powers_of_ten.h

## Purpose
Provides the 128-bit cached powers of ten used by fast decimal-to-binary floating-point conversion, particularly the Eisel-Lemire path.

## Important APIs/Data Structures
- `DETAILED_POWERS_OF_TEN_MIN_EXP_10` and `MAX_EXP_10` define the covered decimal exponent range, -348 through 347.
- `exp10_to_exp2(int32_t)` rescales base-10 exponents using a fixed-point log2(10) approximation.
- `DETAILED_POWERS_OF_TEN[696][2]` stores low/high 64-bit mantissa approximations for each covered power.

## Control Flow
- Lookup users index the table by decimal exponent offset from the minimum exponent.
- The exponent conversion uses `(217706 * exp10) >> 16`, valid for a documented input range.

## Dependencies
- Depends on `stdint_proxy.h`, `common.h`, and `config.h`.
- The table provenance comment references Wuffs-generated constants, but this header embeds the data directly.

## Integration Points
- Integrated by string-to-float conversion code that needs high-precision cached powers without dynamic computation.
- The constants must match parser assumptions about mantissa ordering and exponent range.

## Risks
- A single incorrect table entry can create hard-to-debug floating conversion errors at specific exponents.
- The source notes a TODO for generated-table tooling; manual edits are high risk.
- Large static data increases compile/input size and should remain constexpr-only.

## Test/Build Signals
- Tests should include decimal inputs near min/max exponent boundaries and halfway rounding cases.
- Regeneration checks should compare the full table against the known generator output.
