# Research: sources/gcc/libstdc++-v3/testsuite/experimental/simd/tests/remqo.cc

## Purpose
- Validates `remquo` overloads by comparing both returned remainders and side-channel quotient outputs.

## Important APIs/Data Structures
- `test<V>()` is the file-local entry point; the surrounding SIMD harness instantiates it for multiple vector types and ABI tags.
- Primary APIs and helpers under test: `remquo` remainder vectors plus quotient-side outputs; NaN scrubbing helpers before scalar reference comparison.
- The file depends on comparison/reporting utilities supplied by the shared SIMD test headers, especially `bits/main.h` and transitively `bits/verify.h`.

## Control Flow
- The file is organized around a generic `test<V>()` entry point, so the same logic is replayed for many SIMD instantiations supplied elsewhere by the harness.
- Runtime control flow is still deterministic: short loops walk lanes or sample values and compare them to fixed scalar references.
- Masked branches are routed through `where(...)` proxies so the test can observe selective lane updates without branching on each lane manually.

## Dependencies
- The file directly includes `"bits/main.h"`.
- `bits/main.h` is the unlisted harness dependency that appears to provide vector instantiation, sample-value helpers, and macro scaffolding for the SIMD suite.

## Integration Points
- This file integrates with the SIMD testsuite by exporting `test<V>()`, which the external harness can instantiate across many scalar types and ABI tags.
- Failure reporting routes through the shared helpers in `bits/verify.h`, so changes in ULP policy or diagnostic formatting there affect this file immediately.
- The tested behavior crosses user-facing APIs with ABI/layout machinery, making this file an integration point between library templates and target-specific vector implementations.

## Risks
- The main risk is specification drift: this file encodes exact behavior for one narrow API surface, so subtle implementation changes can break it before broader smoke tests notice.

## Test/Build Signals
- No explicit DejaGnu directive is in this file; it relies on surrounding harness conventions for instantiation and execution.
- The file contains 3 visible assertion-style checks/macros, which is a useful proxy for whether it is runtime-heavy, compile-only, or mostly a helper header.
- Scheduler/build hints are encoded in file comments: only=float|double|ldouble * * *, expensive=* [1-9] * *.
