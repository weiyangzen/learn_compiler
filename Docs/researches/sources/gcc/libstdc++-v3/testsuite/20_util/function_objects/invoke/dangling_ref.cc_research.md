# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function_objects/invoke/dangling_ref.cc

## Purpose
This compile-only test covers `std::invoke` and related invocation rules across callable categories. The file-specific emphasis is reference-lifetime hazards when invocation machinery forwards or stores references, using only the scenarios encoded directly in `dangling_ref.cc`.

## Important APIs/Data Structures
- Primary standard entities: `invoke_r`
- Feature-test macros: none identified in the file body.
- Local helper types: none identified in the file body.
- Direct includes: `functional`

## Control Flow
Most of the work happens at namespace scope through `3` compile-time assertions and template instantiations. There is no runtime driver; success means the file compiles (or fails to compile, for negative cases) with the expected substitutions and overloads.

## Dependencies
- Headers used directly: `functional`
- Harness and support: DejaGNU `{ dg-* }` directives embedded in source comments

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that compile-focused coverage does not exercise ABI, runtime state, or performance-sensitive behavior.

## Test/Build Signals
- DejaGNU directives: `// { dg-do compile { target c++23 } }`
- Static assertions: `3`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `0` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `0`; includes detected: `1`.
