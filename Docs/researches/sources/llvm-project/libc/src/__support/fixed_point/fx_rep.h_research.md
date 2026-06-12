# Research: sources/llvm-project/libc/src/__support/fixed_point/fx_rep.h

## Purpose
Defines fixed-point type metadata: storage width, sign/integer/fraction bit counts, extrema, epsilon, and comparison storage type.

## Important APIs/Data Structures
- `internal::Storage<Bits>` maps bit counts up to 64 to unsigned integer storage types.
- `FXRep<T>` specializations describe each signed/unsigned `fract` and `accum` width.
- Saturated fixed-point specializations inherit the metadata of their non-saturated counterparts.

## Control Flow
- All metadata is available only under `LIBC_COMPILER_HAS_FIXED_POINT`.
- Each specialization exposes `MIN`, `MAX`, `ZERO`, `EPS`, `ONE_HALF`, `ONE_FOURTH`, `StorageType`, and `CompType`.

## Dependencies
- Depends on `stdint_proxy.h`, public stdfix macros, libc type traits, attributes, and config.
- Uses fixed-point constants such as `SFRACT_FBIT`, `ACCUM_MAX`, and literal suffixes from the compiler/stdfix environment.

## Integration Points
- Consumed by `fx_bits.h`, `sqrt.h`, and any fixed-point implementation that needs representation metadata.
- The metadata is the source of truth for masks, shifts, and saturation limits.

## Risks
- Any mismatch with compiler fixed-point ABI creates incorrect bit manipulation downstream.
- The checkout contains a duplicated `using Type = unsigned accum;` line in the `FXRep<unsigned accum>` specialization, which may be benign but is a warning-quality issue.
- Storage supports at most 64 total bits; wider fixed-point types would need new metadata.

## Test/Build Signals
- Compile tests should instantiate every specialization when fixed-point support is enabled.
- Static assertions or unit tests should confirm bit lengths, extrema, and storage type choices match stdfix macros.
