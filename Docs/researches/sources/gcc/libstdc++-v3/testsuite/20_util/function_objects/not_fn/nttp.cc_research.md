# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function_objects/not_fn/nttp.cc

## Purpose
This runtime test covers `std::not_fn` wrappers, including newer NTTP and constexpr forms. The file-specific emphasis is non-type template parameter callable wrappers and how they preserve cv/ref and binding semantics, using only the scenarios encoded directly in `nttp.cc`.

## Important APIs/Data Structures
- Primary standard entities: `not_fn`, `is_empty_v`, `is_invocable`, `move`
- Feature-test macros: none identified in the file body.
- Local helper types: `F`, `abstract`, `derived`, `Boolean`, `NonNegatable`, `quals`
- Top-level helper functions: `test01`, `test04`, `test05`, `test06`, `test07`, `test08`
- Direct includes: `functional`, `testsuite_hooks.h`

## Control Flow
Execution is organized around helper functions such as `test01`, `test04`, `test05`, `test06`, `test07`, `test08`. `main` invokes those helpers, and each helper isolates one scenario before checking the result with either `VERIFY` or ordinary return-based success.

## Dependencies
- Headers used directly: `functional`, `testsuite_hooks.h`
- Harness and support: `testsuite_hooks.h` for `VERIFY`-style assertions, DejaGNU `{ dg-* }` directives embedded in source comments

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that the runtime scenarios are handcrafted and may not span all cv/ref, exception, or allocator interactions for the facility.

## Test/Build Signals
- DejaGNU directives: `// { dg-do run { target c++26 } }`
- Static assertions: `4`.
- Runtime VERIFY checks: `16`.
- Expected diagnostics: `0` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `7`; includes detected: `2`.
