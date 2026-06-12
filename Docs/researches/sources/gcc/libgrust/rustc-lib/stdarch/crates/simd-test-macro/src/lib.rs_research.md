# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/simd-test-macro/src/lib.rs

## Purpose
This file implements the `#[simd_test(enable = "...")]` proc-macro attribute used to turn intrinsic test functions into architecture-aware `#[test]` cases.

## Important APIs/Data Structures
The main API is `#[proc_macro_attribute] pub fn simd_test(...)`. Supporting helpers are `string(&str) -> TokenTree` and `find_name(TokenStream) -> Ident`. Important token-side data structures come from `proc_macro2`, including `TokenStream`, `TokenTree`, `Ident`, `Literal`, and `Delimiter`.

## Control Flow
The macro parses the attribute tokens and requires the exact form `enable = "feature"`. It splits the feature string into a list, determines the target architecture from the `TARGET` environment variable, chooses the corresponding `is_*_feature_detected` macro, optionally forces MIPS/MIPS64 tests because of a documented qemu bug, and optionally adds `#[ignore]` when `STDSIMD_TEST_NORUN` is set. It then emits a wrapper `#[test]` function that checks runtime feature availability before calling the inner unsafe test body, which is nested and annotated with `#[target_feature(enable = ...)]`.

## Dependencies
The file depends on the compiler proc-macro ABI, `proc_macro2`, `quote`, and environment variables from `std::env`. Generated code depends on downstream availability of `stdarch_test::assert_skip_test_ok` and the relevant runtime feature-detection macros.

## Integration Points
This macro is a central integration layer between individual intrinsic tests and the `std_detect` feature-detection system. It also encodes CI policy for MIPS targets and the `STDSIMD_TEST_NORUN` escape hatch. Any file using `#[simd_test]` relies on this expansion strategy.

## Risks
The parser is intentionally strict and panics on malformed attributes, so small syntax drift will fail compilation. Behavior also depends on the `TARGET` environment variable having a supported triple prefix. The generated nested function pattern is subtle and could break if compiler rules around proc-macro expansion or target-feature nesting change.

## Test/Build Signals
There are no unit tests in this file, so confidence comes from broad downstream use. Explicit panic messages, the forced-test workaround comments for MIPS, and the `#[ignore]` path for `STDSIMD_TEST_NORUN` are strong signals of expected build/test environments and known portability issues.
