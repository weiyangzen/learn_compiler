# Research: sources/gcc/libstdc++-v3/testsuite/20_util/reference_wrapper/compare.cc

## Purpose
Exercises comparison metafunctions for std::reference_wrapper, including equality and relational ordering across normalized, signed, and edge-case ratios.
This is a feature availability and semantic coverage; The file first checks the feature-test macro contract and then exercises representative trait or runtime behavior for the feature.

## Important APIs/Data Structures
- Primary library surface: `std::reference_wrapper`.
- Public headers under test: `<functional>`, `<string_view>`.
- Local helper types: `A`, `B`, `C`, `D`, `ValArray`, `ComparesAsInt`.
- Test entry points/helpers: `f()`.
- Feature gates checked directly: `__cpp_lib_reference_wrapper`.

## Control Flow
- The translation unit relies on compile-time checking inside `f()` or namespace-scope assertions.
- Compile-time validation is carried by `8` `static_assert` checks or equivalent dependent type formation.

## Dependencies
- Standard library dependencies: `<functional>`, `<string_view>`.

## Integration Points
- Integrates with the library’s feature-test macro surface, so header versioning and implementation availability must stay aligned.
- This case plugs into the broader `reference_wrapper` matrix that covers construction, invocation, deduction, common-reference behavior, and diagnostics.

## Risks
- The test is small, but it still depends on public-header behavior remaining stable across language modes and target-specific harness options.

## Test/Build Signals
- Harness mode: `compile { target c++26 `.
- Language mode signal: `c++26`.
- Passing is purely a compile-time signal: type formation and `static_assert` evaluation must succeed.
- Preprocessor checks fail early if the header advertises the wrong feature-test macro value.
