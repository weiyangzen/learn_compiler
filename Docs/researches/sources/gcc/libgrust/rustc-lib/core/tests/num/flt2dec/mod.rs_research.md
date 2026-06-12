# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/mod.rs

## Purpose
This file is the shared harness for float-to-decimal formatting tests. It provides helper macros, reference-value checks, and reusable test entry points that both the Dragon and Grisu strategy modules call to verify shortest-format and exact-format behavior.

## Important APIs and Data Structures
The file imports `decode`, `DecodableFloat`, `Decoded`, `FullDecoded`, `Formatted`, `Part`, `Sign`, `MAX_SIG_DIGITS`, and the high-level formatting adapters `to_shortest_str`, `to_shortest_exp_str`, `to_exact_exp_str`, and `to_exact_fixed_str`. Its main internal building blocks are `decode_finite`, `check_shortest!`, `check_exact!`, `try_exact!`, `try_fixed!`, `TestableFloat`, and `to_string_with_parts`. It also exposes `pub use test::Bencher`, though no benchmarks appear in the listed subset.

## Control Flow
The harness starts by normalizing finite decoded values and by defining macros that compare byte buffers and decimal exponents against expected golden outputs. `check_exact` and `check_exact_one` expand those comparisons across rounding widths, fixed-width requests, and tie-to-even cases. The next layer provides shared sanity suites for `f32` and `f64`, including many historically difficult cases and long exact decimal goldens derived from published conversion stress sets. The final section validates the user-facing string assembly helpers for plain, exponent, exact-exponent, and exact-fixed output across sign policies, infinities, NaNs, subnormals, and extremely large requested precisions. Child modules `estimator`, `strategy::{dragon, grisu}`, and `random` all call into these exported helpers.

## Dependencies
Dependencies include `std::mem::MaybeUninit`, `std::{fmt, str}`, `core::num::flt2dec::*`, and an external C `ldexp` symbol used by `ldexp_f64`. The test root's `flt2dec`, `test`, and related feature gates are required.

## Integration Points
This file is the center of the flt2dec subset. [`strategy/dragon.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/strategy/dragon.rs) and [`strategy/grisu.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/strategy/grisu.rs) plug their formatter functions into the shared sanity and string tests. [`estimator.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/estimator.rs) and [`random.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/flt2dec/random.rs) also depend on helpers defined here.

## Risks
This file is sensitive to exact decimal rendering and to platform math/runtime behavior. The use of external `ldexp` and the strategy-specific comments about MSVC `exp2` behavior show that some "formatting" failures are actually runtime-library differences. The enormous-output tests are also performance-heavy, which is why several branches bail out under `miri`.

## Test/Build Signals
Signals include many exported helper functions invoked by child modules, plus assertion-heavy sanity checks and output-string construction tests. Build success requires the root crate's feature gates and a working `extern "C" fn ldexp`.
