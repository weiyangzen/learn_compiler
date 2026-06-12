# Research: sources/gcc/libstdc++-v3/testsuite/20_util/headers/functional/synopsis.cc

## Purpose
This compile-only test covers `<functional>` synopsis and namespace contracts. The file-specific emphasis is that the public header synopsis matches the standard-required declarations, using only the scenarios encoded directly in `synopsis.cc`. It also checks the feature-test macro contract via `__cpp_lib_not_fn`, `__cpp_lib_bind_front`, `__cpp_lib_bind_back`.

## Important APIs/Data Structures
- Primary standard entities: `is_nothrow_constructible`, `decay_t`
- Feature-test macros: `__cpp_lib_not_fn`, `__cpp_lib_bind_front`, `__cpp_lib_bind_back`
- Local helper types: `Arg`, `Result`, `unary_function`, `Arg1`, `Arg2`, `binary_function`, `T`, `plus`, `minus`, `multiplies`, ...
- Direct includes: `functional`

## Control Flow
Control flow is intentionally shallow. The testcase mostly instantiates templates, performs direct calls, and relies on the compiler or the DejaGNU harness to treat successful compilation as success.

## Dependencies
- Headers used directly: `functional`
- Harness and support: DejaGNU `{ dg-* }` directives embedded in source comments

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that compile-focused coverage does not exercise ABI, runtime state, or performance-sensitive behavior.

## Test/Build Signals
- DejaGNU directives: `// { dg-do compile }`; `// { dg-require-normal-namespace "" }`; `// { dg-options "-Wno-deprecated-declarations" }`
- Static assertions: `0`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `0` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `0`; includes detected: `1`.
