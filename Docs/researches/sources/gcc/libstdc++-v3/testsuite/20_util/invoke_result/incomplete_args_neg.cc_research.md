# Research: sources/gcc/libstdc++-v3/testsuite/20_util/invoke_result/incomplete_args_neg.cc

## Purpose
This compile-only test covers `std::invoke_result` substitution behavior for incomplete types. The file-specific emphasis is substitution failures caused by incomplete argument types, using only the scenarios encoded directly in `incomplete_args_neg.cc`.

## Important APIs/Data Structures
- Primary standard entities: `invoke_result`
- Feature-test macros: none identified in the file body.
- Local helper types: `X`
- Top-level helper functions: `test01`
- Direct includes: `type_traits`

## Control Flow
Control flow is intentionally shallow. The testcase mostly instantiates templates, performs direct calls, and relies on the compiler or the DejaGNU harness to treat successful compilation as success.

## Dependencies
- Headers used directly: `type_traits`
- Harness and support: DejaGNU `{ dg-* }` directives embedded in source comments

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that compile-focused coverage does not exercise ABI, runtime state, or performance-sensitive behavior.

## Test/Build Signals
- DejaGNU directives: `// { dg-do compile { target c++17 } }`; `// { dg-error "must be a complete class" "" { target *-*-* } 0 }`; `std::invoke_result<int(X), X>();		// { dg-error "required from here" }`; `std::invoke_result<int(int, X), int, X>();		// { dg-error "required from here" }`; `std::invoke_result<int(int, X), X, int>();		// { dg-error "required from here" }`; `std::invoke_result<int(X&), X&>();		// { dg-bogus "required from here" }`; ...
- Static assertions: `0`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `4` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `1`; includes detected: `1`.
