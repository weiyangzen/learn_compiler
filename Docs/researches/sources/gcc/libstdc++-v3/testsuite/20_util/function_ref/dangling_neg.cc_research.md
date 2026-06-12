# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function_ref/dangling_neg.cc

## Purpose
This compile-only test covers the proposed C++26 `std::function_ref` and `constant_wrapper` surface. The file-specific emphasis is compile-time rejection of dangling `function_ref` bindings, using only the scenarios encoded directly in `dangling_neg.cc`.

## Important APIs/Data Structures
- Primary standard entities: `function_ref`, `string`
- Feature-test macros: none identified in the file body.
- Local helper types: `Empty`, `NonEmpty`, `InstanceWins`, `EmptyET`, `NonEmptyET`, `InstanceWinsET`
- Top-level helper functions: `create`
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
- DejaGNU directives: `// { dg-do compile { target c++26 } }`; `constexpr auto vLambda = create([](int x, int y) { return x + y; }); // { dg-error "is not a constant expression" }`; `constexpr auto vEmpty = create(Empty{}); // { dg-error "is not a constant expression" }`; `constexpr auto vNonEmpty = create(NonEmpty{3}); // { dg-error "is not a constant expression" }`; `constexpr auto vInstanceWins = create(InstanceWins{}); // { dg-error "is not a constant expression" }`; `constexpr auto vEmptyET = create(EmptyET{}); // { dg-error "is not a constant expression" }`; ...
- Static assertions: `0`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `9` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `1`; includes detected: `1`.
