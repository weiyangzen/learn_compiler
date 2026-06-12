# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function_objects/not_fn/nttp_neg.cc

## Purpose
This compile-only test covers `std::not_fn` wrappers, including newer NTTP and constexpr forms. The file-specific emphasis is ill-formed non-type template parameter usage and the associated substitution or diagnostic path, using only the scenarios encoded directly in `nttp_neg.cc`.

## Important APIs/Data Structures
- Primary standard entities: `not_fn`
- Feature-test macros: none identified in the file body.
- Local helper types: `A`
- Top-level helper functions: `main`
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
- DejaGNU directives: `//  { dg-do compile { target c++26 } }`; `(void) std::not_fn<nfp>()();  // { dg-error "here" }`; `return std::not_fn<nmfp>()(a);  // { dg-error "here" }`; `// { dg-error "static assertion failed" "" { target *-*-* } 0 }`
- Static assertions: `0`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `3` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `1`; includes detected: `1`.
