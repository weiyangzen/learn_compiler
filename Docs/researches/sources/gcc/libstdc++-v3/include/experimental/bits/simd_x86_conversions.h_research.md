# Research: sources/gcc/libstdc++-v3/include/experimental/bits/simd_x86_conversions.h

## Purpose
This header implements x86-specific fast paths for `std::experimental::simd` vector conversions. Its job is to replace generic element-wise conversion with ISA-aware paths that exploit SSE, AVX, and AVX-512 intrinsics while preserving a scalar fallback when a direct vectorized route is unavailable.

## Important APIs/Data Structures
- `__convert_x86<_To, _V, _Traits>(_V __v)`: primary one-input conversion overload.
- `__convert_x86<_To, _V, _Traits>(_V __v0, _V __v1)`: multi-register overload used when two source vectors combine into one wider destination.
- `_VectorTraits<_To>` and `_Traits`: provide source/destination element types and lane counts.
- Helpers such as `__to_intrin`, `__intrin_bitcast`, `__vector_bitcast`, `__concat`, `__extract_part`, `__zero_extend`, and `__vector_convert`.
- Feature-test constants such as `__have_avx2`, `__have_avx512f`, `__have_avx512bw`, `__have_avx512vl`, `__have_sse4_1`, and `__have_ssse3`.

## Control Flow
- The one-argument overload begins by classifying the source and destination register widths (`xmm`, `ymm`, `zmm`) and the source/destination scalar categories (integral, signed, unsigned, floating).
- It first handles structural cases: splitting wide input when AVX2 is unavailable, concatenating narrow input into a wider destination, bit reinterpretation when source and destination element widths match, zero-extension when destination registers are larger, and truncation when input registers are larger.
- It then enters a long `if constexpr` dispatch tree keyed by concrete conversion families such as `i64->i32`, `i16->i8`, `f32->u32`, `u64->f64`, and `f64->f32`. Each branch prefers the best intrinsic supported by the current ISA and falls back to shuffle/unpack sequences or scalar conversion when needed.
- The two-argument overload repeats the same classification logic but first decides whether the ISA can concatenate the two input vectors and reuse the one-argument implementation; otherwise it uses dedicated multi-input cases.
- The final fallback is `__vector_convert<_To>(...)`, which performs element-wise conversion for cases not handled by an intrinsic specialization.

## Dependencies
- Internal simd/vector support types and helpers from neighboring libstdc++ experimental simd headers.
- x86 intrinsic types and operations such as `_mm_*`, `_mm256_*`, and `_mm512_*`.
- Compile-time type traits like `is_integral_v`, `is_floating_point_v`, `is_signed_v`, and `is_unsigned_v`.
- GCC/libstdc++ feature macros that expose target ISA availability.

## Integration Points
- This header is an implementation detail for the experimental simd stack, not a public standalone API.
- It plugs into generic simd conversion machinery through `_Traits`, `_VectorTraits`, and helper conversion functions.
- Consumers are higher-level simd wrappers that ask for conversions between vector element types and expect target-specific acceleration where possible.

## Risks
- Correctness depends on subtle register-width and sign/zero-extension logic; mistakes here can silently corrupt data across many lanes.
- ISA gating is strict: several branches rely on `static_assert` to prevent unsupported builds, so target-feature mismatches can become compile failures instead of runtime fallbacks.
- The file contains many shuffle-mask and unpack sequences that are hard to audit and easy to regress.
- Numeric edge cases differ by conversion family, especially float-to-unsigned and float-to-integer truncation paths.
- The code size is large and branch-heavy; maintenance cost is high, and duplicated decision logic exists between the one-input and two-input overloads.

## Test/Build Signals
- Only active for `__cplusplus >= 201703L`.
- Build behavior depends heavily on x86 target feature macros; unsupported integral widening/narrowing combinations intentionally fail at compile time via `static_assert`.
- Presence of explicit scalar fallbacks indicates the file is meant to compile across multiple ISA levels, but performance and exact path selection vary by target.
- There are no tests in this header itself; the main build signal is whether simd code for a given target instantiates the intended intrinsic branch without hitting `__assert_unreachable` or the generic fallback unexpectedly.
