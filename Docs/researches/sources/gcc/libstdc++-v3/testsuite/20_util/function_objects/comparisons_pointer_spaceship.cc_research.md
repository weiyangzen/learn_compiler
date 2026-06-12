# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function_objects/comparisons_pointer_spaceship.cc

## Purpose
This runtime test covers pointer comparison functors in the presence of C++20 three-way comparison rules. The file-specific emphasis is compile-time invariants expressed directly with `static_assert`, using only the scenarios encoded directly in `comparisons_pointer_spaceship.cc`.

## Important APIs/Data Structures
- Primary standard entities: `strcmp`, `strong_ordering`, `nullptr_t`, `less`, `ranges`, `greater`, `less_equal`, `greater_equal`, `compare_three_way`, `weak_ordering`, ...
- Feature-test macros: none identified in the file body.
- Local helper types: `CStrNone`, `CStrMem`, `CStrFriend`, `CStrFree`, `CStrMixed`, `ReturnVoid`, `NoOperators`, `ReturnOrd`, `ReturnInt`, `CustomOrd`
- Top-level helper functions: `test_relational`, `test_relational_type`, `test_relational_return`, `test_spaceship`, `test_spaceship_type`, `test_std_ordering`, `test_no_relational`, `test_no_relational_type`, `test_no_relational_return`
- Direct includes: `compare`, `cstring`, `functional`, `testsuite_hooks.h`

## Control Flow
Execution is organized around helper functions such as `test_relational`, `test_relational_type`, `test_relational_return`, `test_spaceship`, `test_spaceship_type`, `test_std_ordering`. `main` invokes those helpers, and each helper isolates one scenario before checking the result with either `VERIFY` or ordinary return-based success.

## Dependencies
- Headers used directly: `compare`, `cstring`, `functional`, `testsuite_hooks.h`
- Harness and support: `testsuite_hooks.h` for `VERIFY`-style assertions, DejaGNU `{ dg-* }` directives embedded in source comments

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that the runtime scenarios are handcrafted and may not span all cv/ref, exception, or allocator interactions for the facility.

## Test/Build Signals
- DejaGNU directives: `// { dg-do run { target c++20 } }`
- Static assertions: `4`.
- Runtime VERIFY checks: `28`.
- Expected diagnostics: `0` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `10`; includes detected: `4`.
