# Research: sources/gcc/libstdc++-v3/testsuite/20_util/integer_comparisons/greater_equal_neg.cc

## Purpose
This compile-only test covers C++20 integer comparison helpers such as `cmp_equal`, `cmp_less`, and `in_range`. The file-specific emphasis is negative coverage for `cmp_greater_equal` style helpers, using only the scenarios encoded directly in `greater_equal_neg.cc`.

## Important APIs/Data Structures
- Primary standard entities: `cmp_greater_equal`
- Feature-test macros: none identified in the file body.
- Local helper types: none identified in the file body.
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
- DejaGNU directives: `// { dg-do compile { target c++20 } }`; `bool a = std::cmp_greater_equal('1', 49); // { dg-error "constexpr" }`; `bool b = std::cmp_greater_equal(50, '2'); // { dg-error "constexpr" }`; `bool c = std::cmp_greater_equal(2, L'2'); // { dg-error "constexpr" }`; `bool d = std::cmp_greater_equal(L'2', 2); // { dg-error "constexpr" }`; `bool e = std::cmp_greater_equal(true, 1); // { dg-error "constexpr" }`; ...
- Static assertions: `0`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `13` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `0`; includes detected: `1`.
