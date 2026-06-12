# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/estimator.rs

## Purpose
This file tests the decimal scaling-factor estimator used during float-to-decimal formatting. The estimator is approximate by design, so the suite checks that it lands on the exact answer or is off by at most one in the accepted direction.

## Important APIs and Data Structures
The only direct API under test is `estimate_scaling_factor` from `core::num::flt2dec::estimator`. The local `assert_almost_eq!` macro encodes the permitted tolerance and prints diagnostic differences before asserting.

## Control Flow
The test first checks hand-picked boundary cases around powers of ten and powers of two, including extremely large mantissas and exponent ranges. It then verifies the documented extreme float-domain endpoints corresponding to `2^-1074` and near-`f64::MAX`. Finally, it sweeps exponents from `-1074..972`, comparing the estimator against `ceil(log10(ldexp(1.0, i)))` computed via the shared `ldexp_f64` helper from the parent module, using a coarse step under `miri` to keep runtime manageable.

## Dependencies
It imports `core::num::flt2dec::estimator::*` and depends on the parent module's `ldexp_f64` helper via `super::ldexp_f64`.

## Integration Points
This file is a child module of [`flt2dec/mod.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/mod.rs), where the `ldexp_f64` helper lives and where the rest of the formatting harness is defined.

## Risks
Because the contract explicitly allows a one-off result, the test is intentionally approximate and would not catch every quality regression in the estimator. It is also performance-sensitive across a wide exponent sweep, which is why `miri` reduces the iteration density.

## Test/Build Signals
There is one `#[test]` function with many assertions and a long exponent sweep. Successful execution is a strong signal that estimator edge conditions and approximation bounds still hold.
