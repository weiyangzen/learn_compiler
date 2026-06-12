# Research: sources/llvm-project/libcxx/test/libcxx/type_traits/no_specializations.verify.cpp

## Purpose
Verifies Clang/libc++ diagnostics reject user specializations of standard type traits and related variable templates.

## Important APIs/Data Structures
Many `<type_traits>` templates and `_v` variable templates, plus `aligned_storage`, `aligned_union`, `conditional`, `enable_if`, `common_reference`, and version-gated traits.

## Control Flow
When `-Winvalid-specialization` is available, macros generate explicit specializations that should each produce expected errors. Version gates include C++20, C++23, and C++26 additions.

## Dependencies
Includes `<type_traits>` and `test_macros.h`; requires Clang verify diagnostic support for the meaningful path.

## Integration Points
Enforces standard-library customization boundaries for type traits.

## Risks
Large diagnostic surface can be brittle as the standard adds traits or compiler wording changes. The file guards unsupported warning modes with `expected-no-diagnostics`.

## Test/Build Signals
C++17 or newer. Passing means forbidden specializations are diagnosed for all covered traits in the active standard mode.
