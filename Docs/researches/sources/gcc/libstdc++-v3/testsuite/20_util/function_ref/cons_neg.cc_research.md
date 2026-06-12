# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function_ref/cons_neg.cc

## Purpose
This compile-only test covers the proposed C++26 `std::function_ref` and `constant_wrapper` surface. The file-specific emphasis is constructor rejection cases that must remain ill-formed, using only the scenarios encoded directly in `cons_neg.cc`.

## Important APIs/Data Structures
- Primary standard entities: `function_ref`, `cw`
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
- DejaGNU directives: `// { dg-do compile { target c++26 } }`; `function_ref<int(S)> fd1(std::cw<fp>);  // { dg-error "from here" }`; `function_ref<int(S)> fd2(std::cw<mdp>); // { dg-error "from here" }`; `function_ref<int(S)> fd3(std::cw<mfp>); // { dg-error "from here" }`; `function_ref<int()> br4(std::cw<fp>, s);  // { dg-error "from here" }`; `function_ref<int()> br5(std::cw<mdp>, s); // { dg-error "from here" }`; ...
- Static assertions: `0`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `8` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `0`; includes detected: `1`.
