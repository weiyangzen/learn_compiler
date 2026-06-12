# Research: sources/gcc/libstdc++-v3/testsuite/experimental/simd/tests/casts.cc

## Purpose
- Verifies explicit SIMD conversion APIs across lane types and ABI shapes.

## Important APIs/Data Structures
- `test<V>()` is the file-local entry point; the surrounding SIMD harness instantiates it for multiple vector types and ABI tags.
- Primary APIs and helpers under test: `std::experimental::simd_cast`; `std::experimental::static_simd_cast`; conversion helper templates that compare sequence-preserving casts across ABI/type pairs.
- Additional file-local helpers visible here: `operator`, `bool`, `casts`.
- The file depends on comparison/reporting utilities supplied by the shared SIMD test headers, especially `bits/main.h` and transitively `bits/verify.h`.

## Control Flow
- The file is organized around a generic `test<V>()` entry point, so the same logic is replayed for many SIMD instantiations supplied elsewhere by the harness.
- `if constexpr` is used to prune cases by lane count, scalar category, or ABI shape at compile time, which is important because many of these APIs are only meaningful for certain vector forms.
- Runtime control flow is still deterministic: short loops walk lanes or sample values and compare them to fixed scalar references.
- Compile-time control flow is part of the test: SFINAE probes distinguish valid overload sets from expressions that must remain ill-formed.

## Dependencies
- The file directly includes `"bits/main.h"`.
- `bits/main.h` is the unlisted harness dependency that appears to provide vector instantiation, sample-value helpers, and macro scaffolding for the SIMD suite.

## Integration Points
- This file integrates with the SIMD testsuite by exporting `test<V>()`, which the external harness can instantiate across many scalar types and ABI tags.
- Failure reporting routes through the shared helpers in `bits/verify.h`, so changes in ULP policy or diagnostic formatting there affect this file immediately.
- The tested behavior crosses user-facing APIs with ABI/layout machinery, making this file an integration point between library templates and target-specific vector implementations.

## Risks
- Type-system regressions are intentionally surfaced. A change in overload participation can fail this file even when runtime behavior still looks correct.

## Test/Build Signals
- No explicit DejaGnu directive is in this file; it relies on surrounding harness conventions for instantiation and execution.
- The file contains 11 visible assertion-style checks/macros, which is a useful proxy for whether it is runtime-heavy, compile-only, or mostly a helper header.
- Scheduler/build hints are encoded in file comments: expensive=* [1-9] * *.
