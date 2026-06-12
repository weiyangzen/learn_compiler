# Research: sources/gcc/libstdc++-v3/testsuite/20_util/hash/chi2_quality.h

## Purpose
This compile-only test covers `std::hash` specializations and hash-quality regression coverage. The file-specific emphasis is distribution quality rather than simple hash availability, using only the scenarios encoded directly in `chi2_quality.h`.

## Important APIs/Data Structures
- Primary standard entities: `vector`, `hash`, `string`
- Feature-test macros: none identified in the file body.
- Local helper types: none identified in the file body.
- Direct includes: `algorithm`, `cstdlib`, `cstdio`, `fstream`, `functional`, `iostream`, `iterator`, `string`, `unordered_set`, `vector`, ...

## Control Flow
The file is a reusable helper rather than a standalone testcase. Its `chi2_hash` routine iterates once over the input container to bucket hashed strings and then iterates over the bucket array to compute the chi-squared statistic.

## Dependencies
- Headers used directly: `algorithm`, `cstdlib`, `cstdio`, `fstream`, `functional`, `iostream`, `iterator`, `string`, `unordered_set`, `vector`, ...
- Harness and support: `testsuite_hooks.h` for `VERIFY`-style assertions

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that compile-focused coverage does not exercise ABI, runtime state, or performance-sensitive behavior; statistical thresholds can miss structured collisions outside the sampled datasets or bucket counts used here.

## Test/Build Signals
- DejaGNU directives: none in the file body.
- Static assertions: `0`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `0` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `0`; includes detected: `11`.
- Explicit loop sites: `2`, indicating aggregate or dataset-driven validation.
