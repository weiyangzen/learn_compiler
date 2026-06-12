# Research: sources/linux/lib/raid/xor/arm64/xor-neon.h

## Purpose

Declares the ARM64 NEON and `eor3` inner XOR entry points used by the glue layer.

## Important APIs and Data Structures

Prototypes `xor_gen_neon_inner()` and `xor_gen_eor3_inner()` with the core `xor_gen` signature.

## Control Flow

- No executable flow; it is a narrow interface between SIMD-compiled code and non-SIMD glue.
- Callers pass destination, source pointer array, source count, and byte length exactly as received from the XOR core.

## Dependencies

- Included by `arm64/xor-neon.c` and `arm64/xor-neon-glue.c`.
- Relies on `xor_impl.h` types indirectly through the including C files.

## Integration Points

- Prevents glue code from needing to include implementation details or intrinsics.
- Keeps the SIMD critical-section boundary explicit.

## Risks

- Prototype drift would break linkage or allow wrappers to call the wrong implementation.
- The header does not enforce SIMD gating; that remains the glue file's responsibility.

## Test and Build Signals

- Build signal is successful cross-object symbol resolution.
- Runtime behavior is covered by the NEON and eor3 template tests through `xor_kunit`.
