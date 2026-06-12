# Research: sources/gcc/libstdc++-v3/testsuite/20_util/scoped_allocator/version.cc

## Purpose
Provides preprocess { target c++17  coverage for std::scoped_allocator_adaptor in the `version` test case.
This is a feature-test macro verification; The translation unit only includes the public header and rejects builds where the advertised `__cpp_lib_*` macro is missing or has the wrong value.

## Important APIs/Data Structures
- Primary library surface: `std::scoped_allocator_adaptor`.
- Public headers under test: `<scoped_allocator>`.
- Feature gates checked directly: `__cpp_lib_allocator_traits_is_always_equal`.

## Control Flow
- There is no runtime path; successful parsing and instantiation is itself the pass condition.

## Dependencies
- Standard library dependencies: `<scoped_allocator>`.
- Harness directives influence the build with `no_pch`.

## Integration Points
- Integrates with the library’s feature-test macro surface, so header versioning and implementation availability must stay aligned.
- The file cross-checks allocator propagation and allocator-aware construction behavior that containers depend on when nesting allocators.

## Risks
- The test is small, but it still depends on public-header behavior remaining stable across language modes and target-specific harness options.

## Test/Build Signals
- Harness mode: `preprocess { target c++17 `.
- Language mode signal: `c++17`.
- Preprocessor checks fail early if the header advertises the wrong feature-test macro value.
