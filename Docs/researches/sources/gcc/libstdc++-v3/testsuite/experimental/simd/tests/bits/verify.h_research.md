# Research: sources/gcc/libstdc++-v3/testsuite/experimental/simd/tests/bits/verify.h

## Purpose
- Shared assertion and diagnostics layer for the experimental SIMD tests. It centralizes boolean verification, value pretty-printing, ULP-based comparison, and anti-optimization helpers so individual test files can stay concise while still failing with rich context.

## Important APIs/Data Structures
- `verify` stores failure state, prints typed diagnostics, and aborts in its destructor after any chained context has been emitted.
- Macros `VERIFY`, `COMPARE`, `ULP_COMPARE`, and `FUZZY_COMPARE` form the assertion surface consumed by sibling SIMD tests.
- `make_value_unknown` and `force_fp_truncation` intentionally block constant folding or excess precision so the tests exercise real runtime behavior.
- The helper also defines shared type aliases (`schar`, `uchar`, `llong`, `ldouble`, and others) used across many test sources.

## Control Flow
- Each assertion macro builds a temporary `verify` object; success is a no-op, while failure records metadata immediately and aborts only after any chained output has been emitted.
- Printing dispatch is type-driven: streamable types use `stringstream`, SIMD values print lane contents, masks print compact bit patterns, and unknown objects fall back to raw hex bytes.
- Conditional FP truncation is inserted only when the platform’s floating evaluation rules could otherwise hide a one-ULP mismatch.

## Dependencies
- The file directly includes `<experimental/simd>`, `<sstream>`, `<iomanip>`, `"ulp.h"`.

## Integration Points
- This header is an internal integration point for the experimental SIMD testsuite: many sibling tests rely on its semantics even though it is not itself a standalone test program.

## Risks
- Alignment and ABI assumptions are central. Backend or ABI regressions can silently corrupt results, so these checks are guarding paths that are easy to break below the library layer.

## Test/Build Signals
- No explicit DejaGnu directive is in this file; it relies on surrounding harness conventions for instantiation and execution.
- The file contains 6 visible assertion-style checks/macros, which is a useful proxy for whether it is runtime-heavy, compile-only, or mostly a helper header.
