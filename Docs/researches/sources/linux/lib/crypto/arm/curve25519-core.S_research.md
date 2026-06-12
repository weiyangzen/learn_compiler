# Research: sources/linux/lib/crypto/arm/curve25519-core.S

## Purpose
This ARMv7 NEON assembly file implements Curve25519 scalar multiplication. It is a hand-optimized Montgomery ladder and field arithmetic implementation adapted for kernel use.

## Important APIs/data structures
The exported entry point is `curve25519_neon(u8 mypublic[CURVE25519_KEY_SIZE], const u8 secret[CURVE25519_KEY_SIZE], const u8 basepoint[CURVE25519_KEY_SIZE])`. The function uses a large aligned stack workspace for field elements, scalar bytes, constants, and intermediate coordinates. It directly clamps the scalar bytes before processing.

## Control flow
The function saves registers, aligns a 704-byte stack frame, initializes constants, copies and clamps the secret scalar, loads the input point into limb representation, then executes a long sequence of NEON field operations and ladder steps. Near the end it performs inversion/final reduction, packs the field element back into 32 output bytes, restores the original stack pointer, and returns.

## Dependencies
It depends on ARMv7-A and NEON (`.arch armv7-a`, `.fpu neon`), Linux linkage macros, and the Curve25519 byte-level ABI defined by the C header.

## Integration points
`arm/curve25519.h` declares this function and dispatches to it when NEON is present and crypto SIMD is usable. Generic Curve25519 remains the fallback.

## Risks
The implementation is large and low-level, so small arithmetic, carry, or stack-offset changes can break scalar multiplication. It must only run inside a safe SIMD section. Constant-time properties depend on preserving the ladder/control structure and avoiding secret-dependent memory behavior.

## Test/build signals
Build requires ARMv7 NEON assembly support. Runtime validation should use Curve25519 known-answer tests, basepoint multiplication, random cross-checks against generic code, clamping behavior, and SIMD-disabled fallback cases.
