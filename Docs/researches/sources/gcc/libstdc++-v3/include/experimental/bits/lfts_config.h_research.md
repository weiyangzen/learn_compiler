# Research: sources/gcc/libstdc++-v3/include/experimental/bits/lfts_config.h

## Purpose

This header is a small configuration and namespace-stitching layer for libstdc++'s experimental Library Fundamentals TS support. Its job is not to implement algorithms, but to expose the inline namespace layout that other experimental headers rely on for symbol placement and versioning.

## Important APIs and Data Structures

- There are no runtime classes or algorithms here.
- The primary exported structure is namespace topology:
  - `std::chrono::experimental::fundamentals_v1`
  - `std::chrono::experimental::fundamentals_v2`
  - `std::experimental::fundamentals_v1`
  - `std::experimental::fundamentals_v2`
  - `std::experimental::literals::string_view_literals`
- The file also defines the Doxygen group for the Library Fundamentals TS components.

## Control Flow

- The file is almost entirely compile-time gating:
  - It activates only for `__cplusplus >= 201402L`.
  - It includes `<bits/c++config.h>` and then conditionally emits namespace definitions only when `_GLIBCXX_INLINE_VERSION` is enabled.
- There is no runtime control flow. All behavior is determined by preprocessor and namespace declarations.

## Dependencies

- Direct dependency: `<bits/c++config.h>`.
- Relies on libstdc++ namespace/version macros such as `_GLIBCXX_VISIBILITY(default)`, `_GLIBCXX_BEGIN_NAMESPACE_VERSION`, and `_GLIBCXX_END_NAMESPACE_VERSION`.
- Depends on the compiler's language-mode macro `__cplusplus` and the library build macro `_GLIBCXX_INLINE_VERSION`.

## Integration Points

- Other experimental TS headers can place declarations into `fundamentals_v1` or `fundamentals_v2` without repeating the namespace scaffolding.
- The `literals::string_view_literals` inline namespace is an integration point for literal operators associated with TS string-view facilities.
- Because these are inline namespaces, the file participates in ABI naming and version selection across the experimental library surface.

## Risks

- The header is tiny, but mistakes here would be high impact:
  - A namespace mismatch would move many experimental symbols to the wrong ABI or logical version.
  - Divergence between `chrono::experimental` and `experimental` namespace policy could create inconsistent lookup behavior.
- The conditional `_GLIBCXX_INLINE_VERSION` branch means symbol placement depends on the broader libstdc++ build configuration; any consumer assuming the namespaces always exist in the same shape could be surprised.

## Test/Build Signals

- The strongest signal is compile-time only:
  - This header must parse cleanly in C++14+ modes.
  - It should be absent or inert in earlier language modes.
- There are no direct runtime tests suggested by the file itself; validation would come from successful compilation and symbol lookup of downstream experimental TS headers that include it.
- Because it uses versioning macros rather than normal code, ABI and namespace-layout checks are the relevant build signal rather than unit-style behavior tests.
