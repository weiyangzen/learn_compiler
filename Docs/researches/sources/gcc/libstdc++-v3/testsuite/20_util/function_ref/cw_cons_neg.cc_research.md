# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function_ref/cw_cons_neg.cc

## Purpose
This compile-only test covers the proposed C++26 `std::function_ref` and `constant_wrapper` surface. The file-specific emphasis is constructor rejection cases that must remain ill-formed, using only the scenarios encoded directly in `cw_cons_neg.cc`.

## Important APIs/Data Structures
- Primary standard entities: `function_ref`, `constant_wrapper`, `cw`
- Feature-test macros: none identified in the file body.
- Local helper types: `S`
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
- DejaGNU directives: `// { dg-do compile { target c++26 } }`; `function_ref<int(constant_wrapper<2>, constant_wrapper<3>)> f2c(std::cw<S{}>); // { dg-error "from here" }`; `// { dg-prune-output "static assertion failed" }`
- Static assertions: `0`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `1` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `0`; includes detected: `1`.
