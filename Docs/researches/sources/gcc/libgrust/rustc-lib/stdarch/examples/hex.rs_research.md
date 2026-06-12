# Research: sources/gcc/libgrust/rustc-lib/stdarch/examples/hex.rs

## Purpose
This example demonstrates runtime dispatch to architecture-optimized code by implementing hex encoding with scalar, SSE4.1, AVX2, and wasm SIMD backends.

## Important APIs/Data Structures
- `hex_encode(src, dst) -> Result<&str, usize>` dispatch function.
- Backend implementations `hex_encode_avx2`, `hex_encode_sse41`, `hex_encode_simd128`, and `hex_encode_fallback`.
- Runtime detection via `is_x86_feature_detected!`.
- Tests and benchmarks embedded under `#[cfg(test)]`.

## Control Flow
`main` reads stdin, allocates a destination buffer, calls `hex_encode`, and prints the resulting string. `hex_encode` checks destination capacity, then on x86 prefers AVX2, then SSE4.1, and on wasm uses the SIMD128 backend. Each vectorized backend processes input in fixed-width chunks, converts nibbles to ASCII with SIMD compares and blends, stores interleaved output, and then delegates the tail to a lower-tier implementation. The fallback iterates byte-by-byte using a lookup table. Tests compare every path against the fallback, including QuickCheck property tests and benches for small/large inputs.

## Dependencies
- `core_arch` intrinsics for x86 and wasm.
- `std_detect` runtime feature macros.
- `quickcheck`, `rand`, and test-only `test` crate.

## Integration Points
This example ties together runtime detection, unsafe target-feature functions, and intrinsic codegen. It is effectively a usage sample for the APIs defined elsewhere in the repo.

## Risks
- Unsafe SIMD loads/stores and pointer arithmetic must stay aligned with chunk sizes.
- Runtime dispatch only covers x86 and wasm; other architectures use the scalar fallback.
- The SSE4.1 QuickCheck gate appears to check `avx2` before running the SSE4.1 backend, which weakens standalone SSE4.1 coverage.

## Test/Build Signals
The file contains unit tests, property tests, and benchmarks, making it unusually well-instrumented for an example.
