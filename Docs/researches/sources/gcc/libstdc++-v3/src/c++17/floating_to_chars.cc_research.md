# Research: sources/gcc/libstdc++-v3/src/c++17/floating_to_chars.cc

## Purpose
This file implements the C++17 floating-point `std::to_chars` overloads for libstdc++ across `float`, `double`, `long double`, optional 128-bit floating types, and internal 16-bit float entrypoints. It is the policy layer above the embedded Ryu conversion code: it selects formatting mode (`fixed`, `scientific`, `general`, `hex`, or plain shortest), handles special values, computes output-length bounds, and chooses between direct Ryu formatting and `sprintf`-style fallbacks for wider formats.

## Important APIs/data structures
- `floating_type_traits<T>` specializes binary layout facts per supported floating type: mantissa bits, exponent bits, implicit leading-bit policy, mantissa storage type, shortest-decimal carrier type, and a `pow10_adjustment_tab` used by fixed-format edge cases.
- `ieee_t<T>` stores a normalized decomposition as `{ mantissa, biased_exponent, sign }`.
- `get_ieee_repr` extracts raw floating-point fields generically, with specializations for IBM `long double`, promoted float16, and promoted bfloat16.
- `floating_to_shortest_scientific` dispatches to `ryu::floating_to_fd32`, `ryu::floating_to_fd64`, or generic 128-bit Ryu conversion.
- `__handle_special_value` formats NaN, infinities, and signed zero consistently for all higher-level entrypoints.
- `__floating_to_chars_hex` implements hexadecimal formatting directly from IEEE fields, including precision trimming and round-to-nearest tie handling.
- `__floating_to_chars_shortest` implements shortest-form formatting for non-hex modes.
- `__floating_to_chars_precision` implements explicit-precision formatting, including `%g`-like general-mode behavior.
- Exported overloads are the `std::to_chars` entrypoints for floating types, plus ABI aliases for compatible long-double and 128-bit modes and cold internal entrypoints `__to_chars_float16_t` / `__to_chars_bfloat16_t`.

## Control flow
The file first embeds Ryu support code into an internal `ryu` namespace, then defines per-type traits and raw-bit decomposition helpers. Public formatting calls enter either `__floating_to_chars_shortest` or `__floating_to_chars_precision`.

All paths start by validating the output range and then calling `__handle_special_value`. For normal values, shortest formatting computes a shortest scientific descriptor `fd`, derives mantissa length and scientific exponent, then resolves the requested format:
- `general` maps to fixed or scientific using `%g`-style exponent thresholds.
- plain `chars_format{}` chooses the shorter of fixed/scientific with custom bounds.
- `scientific` writes directly through `ryu::to_chars`.
- `fixed` with nonnegative decimal exponent either emits mantissa plus zero fill, falls back to `sprintf` for large wide types, or calls `ryu::d2fixed_buffered_n`.
- `fixed` with negative decimal exponent writes the decimal point manually around the shortest mantissa.

Explicit-precision formatting splits by mode:
- `hex` stays in the dedicated hex formatter.
- wide `long double` / 128-bit types go through `sprintf_ld`, then post-process locale radix and append excess trailing zeroes when the requested precision exceeds the effective precision.
- `double`/`float` scientific and fixed modes use Ryu `d2exp_buffered_n` / `d2fixed_buffered_n`, sometimes via an intermediate buffer when bounds are uncertain.
- `general` always formats via scientific Ryu first, rewrites to fixed in-place when `%g` rules require, then trims trailing zeroes and possibly the decimal point.

## Dependencies
- Standard headers: `<charconv>`, `<bit>`, `<cfenv>`, `<cmath>`, `<cstdio>`, `<cstring>`, `<optional>`, `<string_view>`, `<type_traits>`.
- Embedded Ryu implementation files and tables: `common.h`, `digit_table.h`, `d2s_intrinsics.h`, `d2s_full_table.h`, `d2fixed_full_table.h`, `f2s_intrinsics.h`, `d2s.c`, `d2fixed.c`, `f2s.c`, and generic 128-bit Ryu files when enabled.
- Optional libc / libquadmath style hooks: `__sprintfieee128`, `strfromf128`, `sprintf`, `fegetround`, `fesetround`, `nl_langinfo(RADIXCHAR)`.

## Integration points
- Provides the actual libstdc++ implementation behind floating `std::to_chars`.
- Consumes low-level Ryu routines as an internal backend, especially `ryu::to_chars`, `ryu::d2fixed_buffered_n`, and `ryu::d2exp_buffered_n`.
- Adapts ABI compatibility requirements with alias symbols for alternate long-double and `__float128` modes.
- Serves internal float16/bfloat16 formatting through dedicated cold wrappers that reinterpret promoted `float` values back into reduced-precision layouts.

## Risks
- The file mixes several formatting strategies; behavior differences between direct Ryu output and `sprintf` fallbacks are a compatibility risk, especially for locale radix replacement and large `long double` formats.
- Correctness depends on compile-time floating-format configuration such as `LONG_DOUBLE_KIND`, `FLOAT128_TO_CHARS`, and IEEE layout assumptions.
- Hex formatting includes custom rounding and denormal canonicalization logic; off-by-one exponent or nibble handling would surface as exact-text mismatches.
- General-mode rewriting is intentionally manual and buffer-relative; its in-place transformations are sensitive to exponent parsing assumptions and output-length accounting.
- Special handling for IBM128 and promoted float16/bfloat16 relies on bespoke bit reinterpretation rather than a single common extraction path.

## Test/build signals
- The file is guarded by IEEE-format assumptions (`_GLIBCXX_FLOAT_IS_IEEE_BINARY32` and `_GLIBCXX_DOUBLE_IS_IEEE_BINARY64` at the end).
- Numerous `__glibcxx_assert` checks document invariants for output length, mantissa structure, exponent ranges, and buffer rewrites.
- `sprintf_ld` forces `FE_TONEAREST` when available, signaling that rounding-mode stability matters for observable output.
- Optional code paths are feature-macro driven (`FLOAT128_TO_CHARS`, `_GLIBCXX_LONG_DOUBLE_ALT128_COMPAT`, `_GLIBCXX_LONG_DOUBLE_COMPAT`, locale support), so build coverage must exercise multiple ABI/configuration variants.
