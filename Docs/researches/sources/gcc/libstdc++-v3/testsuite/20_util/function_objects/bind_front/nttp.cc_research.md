# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function_objects/bind_front/nttp.cc

## Purpose
This runtime test covers C++26 `std::bind_front` wrapper semantics, especially the NTTP form introduced by P2714. The file-specific emphasis is non-type template parameter callable wrappers and how they preserve cv/ref and binding semantics, using only the scenarios encoded directly in `nttp.cc`. It also checks the feature-test macro contract via `__cpp_lib_bind_front`.

## Important APIs/Data Structures
- Primary standard entities: `bind_front`, `is_same_v`, `is_invocable_v`, `is_invocable_r_v`, `declval`, `ref`, `cref`, `move`, `is_empty_v`
- Feature-test macros: `__cpp_lib_bind_front`
- Local helper types: `F`, `quals`, `S`, `CountedArg`
- Top-level helper functions: `test01`, `testTarget`, `testBoundArgs`, `testCallArgs`, `test03`, `test03a`, `test04`, `testMaterialization`
- Direct includes: `functional`, `testsuite_hooks.h`

## Control Flow
Execution is organized around helper functions such as `test01`, `testTarget`, `testBoundArgs`, `testCallArgs`, `test03`, `test03a`. `main` invokes those helpers, and each helper isolates one scenario before checking the result with either `VERIFY` or ordinary return-based success.

## Dependencies
- Headers used directly: `functional`, `testsuite_hooks.h`
- Harness and support: `testsuite_hooks.h` for `VERIFY`-style assertions, DejaGNU `{ dg-* }` directives embedded in source comments

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that the runtime scenarios are handcrafted and may not span all cv/ref, exception, or allocator interactions for the facility.

## Test/Build Signals
- DejaGNU directives: `// { dg-do run { target c++26 } }`; `// { dg-add-options no_pch }`
- Static assertions: `27`.
- Runtime VERIFY checks: `41`.
- Expected diagnostics: `0` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `9`; includes detected: `2`.
