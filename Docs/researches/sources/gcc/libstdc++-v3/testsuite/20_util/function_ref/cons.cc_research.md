# Research: sources/gcc/libstdc++-v3/testsuite/20_util/function_ref/cons.cc

## Purpose
This compile-only test covers the proposed C++26 `std::function_ref` and `constant_wrapper` surface. The file-specific emphasis is compile-time invariants expressed directly with `static_assert`, using only the scenarios encoded directly in `cons.cc`. It also checks the feature-test macro contract via `__cpp_lib_function_ref`.

## Important APIs/Data Structures
- Primary standard entities: `constant_wrapper`, `function_ref`, `is_default_constructible_v`, `is_nothrow_copy_constructible_v`, `is_nothrow_move_constructible_v`, `is_nothrow_constructible_v`, `is_constructible_v`, `is_trivially_copyable_v`, `nullptr_t`, `cw`, ...
- Feature-test macros: `__cpp_lib_function_ref`
- Local helper types: `S`, `M`, `Q`, `L`, `R`
- Top-level helper functions: `test_constexpr`, `test_instantiation`
- Direct includes: `functional`

## Control Flow
Most of the work happens at namespace scope through `68` compile-time assertions and template instantiations. There is no runtime driver; success means the file compiles (or fails to compile, for negative cases) with the expected substitutions and overloads.

## Dependencies
- Headers used directly: `functional`
- Harness and support: DejaGNU `{ dg-* }` directives embedded in source comments

## Integration Points
The file plugs into the GCC/libstdc++ testsuite rather than an application binary. Its main integration points are the public standard header under test, the testsuite helper headers, and any target or language-mode selectors carried in the `{ dg-* }` lines. It therefore acts as a narrow contract check for one slice of the library surface, not as an end-to-end integration test.

## Risks
The main risks are that compile-focused coverage does not exercise ABI, runtime state, or performance-sensitive behavior.

## Test/Build Signals
- DejaGNU directives: `// { dg-do compile { target c++26 } }`; `// { dg-add-options no_pch }`
- Static assertions: `68`.
- Runtime VERIFY checks: `0`.
- Expected diagnostics: `0` `dg-error` markers and `0` `dg-warning` markers.
- Top-level functions detected: `2`; includes detected: `1`.
