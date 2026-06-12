# Research: sources/gcc/libgfortran/kinds-override.h

## Purpose
`kinds-override.h` provides manual corrections on top of automatically detected kind information. In this slice it mainly adds explicit support for `REAL(17)` and `COMPLEX(17)` backed by `_Float128` on little-endian PowerPC64 configurations.

## Important APIs/data structures
- Typedefs `GFC_REAL_17` and `GFC_COMPLEX_17`.
- Feature macros `HAVE_GFC_REAL_17`, `HAVE_GFC_COMPLEX_17`, and `GFC_REAL_17_IS_FLOAT128`.
- Literal and limits macros such as `GFC_REAL_17_HUGE`, `GFC_REAL_17_LITERAL_SUFFIX`, `GFC_REAL_17_LITERAL`, `GFC_REAL_17_DIGITS`, and `GFC_REAL_17_RADIX`.
- Guard `#error "Where has _Float128 gone?"` if configuration claims float128-backed real16 but the compiler environment does not expose `HAVE_FLOAT128`.

## Control flow
- The header is purely conditional preprocessing.
- It first validates that `_Float128` support implied by other configuration is actually present.
- It then enables the `REAL(17)` family only for the precise platform tuple encoded in the long `#if`.
- Literal formatting switches between IEC 60559 `f128` suffixes and quadmath `q` suffixes depending on `USE_IEC_60559`.

## Dependencies
- Consumed after `mk-kinds-h.sh` generated detection data, so it depends on upstream configuration macros like `GFC_REAL_16_IS_FLOAT128`, `HAVE_FLOAT128`, and `USE_IEC_60559`.
- It is referenced indirectly by headers and code that build descriptor types and formatting routines for kind 17.

## Integration points
- `libgfortran.h` uses these macros to declare `gfc_array_r17`, `gfc_array_c17`, dtype tags, and IEEE128 helper prototypes.
- `write_float.def` and generated intrinsic code conditionally compile `REAL(17)` support based on the macros established here.

## Risks
- The platform condition is intentionally narrow; if ABI support expands or changes, this file can become stale even when automatic detection changes.
- Literal suffix differences between IEC 60559 and quadmath paths can cause subtle compile failures if the toolchain macros are inconsistent.
- Because this overrides generated detection, mismatches can create build-time or runtime ABI inconsistencies instead of simple feature omission.

## Test/build signals
- The explicit `#error` is a build signal that this file is meant to fail fast when configuration and compiler capabilities diverge.
- The one-line platform condition is designed to be greppable by scripts, which suggests the build system post-processes or audits it.
- Runtime coverage is likely indirect: successful compilation of kind-17 descriptors, formatting, and intrinsic implementations is the main validation path.
