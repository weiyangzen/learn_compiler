# Research: sources/gcc/libstdc++-v3/testsuite/20_util/headers/utility/synopsis.cc

## Purpose
This compile-only test covers `<utility>` synopsis utilities and legacy namespace hooks. The file-specific emphasis is that the public header synopsis matches the standard-required declarations, using only the scenarios encoded directly in `synopsis.cc`.

## Important APIs/Data Structures
- Primary standard entities: `swap`
- Feature-test macros: none identified in the file body.
- Local helper types: `T`, `U`, `integer_sequence`, `T1`, `T2`, `pair`, `piecewise_construct_t`, `in_place_t`, `in_place_type_t`, `in_place_index_t`, ...
- Direct includes: `utility`

## Control Flow
Control flow is intentionally shallow. The testcase mostly instantiates templates, performs direct calls, and relies on the compiler or the DejaGNU harness to treat successful compilation as success.

## Dependencies
- Headers used directly: `utility`
- Harness and support: DejaGNU `{ dg-* }` directives embedded in source comments

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that compile-focused coverage does not exercise ABI, runtime state, or performance-sensitive behavior.

## Test/Build Signals
- DejaGNU directives: `// { dg-do compile }`; `// { dg-require-normal-namespace "" }`
- Static assertions: `0`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `0` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `0`; includes detected: `1`.
