# Research: sources/gcc/libstdc++-v3/testsuite/20_util/hash/requirements/explicit_instantiation.cc

## Purpose
This compile-only test covers `std::hash` specializations and hash-quality regression coverage. The file-specific emphasis is explicit instantiation of the standard trait template, using only the scenarios encoded directly in `explicit_instantiation.cc`.

## Important APIs/Data Structures
- Primary standard entities: `hash`, `string`, `error_code`, `error_condition`, `wstring`
- Feature-test macros: none identified in the file body.
- Local helper types: `std`
- Direct includes: `functional`, `string`, `system_error`

## Control Flow
Control flow is intentionally shallow. The testcase mostly instantiates templates, performs direct calls, and relies on the compiler or the DejaGNU harness to treat successful compilation as success.

## Dependencies
- Headers used directly: `functional`, `string`, `system_error`
- Harness and support: DejaGNU `{ dg-* }` directives embedded in source comments

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that compile-focused coverage does not exercise ABI, runtime state, or performance-sensitive behavior.

## Test/Build Signals
- DejaGNU directives: `// { dg-do compile { target c++11 } }`
- Static assertions: `0`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `0` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `0`; includes detected: `3`.
