# Research: sources/gcc/libstdc++-v3/testsuite/20_util/integer_comparisons/greater_equal.cc

## Purpose
This runtime test covers C++20 integer comparison helpers such as `cmp_equal`, `cmp_less`, and `in_range`. The file-specific emphasis is compile-time invariants expressed directly with `static_assert`, using only the scenarios encoded directly in `greater_equal.cc`.

## Important APIs/Data Structures
- Primary standard entities: `numeric_limits`, `cmp_greater_equal`
- Feature-test macros: none identified in the file body.
- Local helper types: none identified in the file body.
- Top-level helper functions: `test01`, `test02`, `test03`
- Direct includes: `utility`, `limits`, `testsuite_hooks.h`

## Control Flow
Execution is organized around helper functions such as `test01`, `test02`, `test03`. `main` invokes those helpers, and each helper isolates one scenario before checking the result with either `VERIFY` or ordinary return-based success.

## Dependencies
- Headers used directly: `utility`, `limits`, `testsuite_hooks.h`
- Harness and support: `testsuite_hooks.h` for `VERIFY`-style assertions, DejaGNU `{ dg-* }` directives embedded in source comments

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that the runtime scenarios are handcrafted and may not span all cv/ref, exception, or allocator interactions for the facility.

## Test/Build Signals
- DejaGNU directives: `// { dg-do run { target c++20 } }`
- Static assertions: `1`.
- Runtime VERIFY checks: `19`.
- Expected diagnostics: `0` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `4`; includes detected: `3`.
