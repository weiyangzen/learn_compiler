# Research: sources/llvm-project/libcxx/include/__iterator/wrap_iter.h

## Purpose

`wrap_iter.h` defines libc++'s internal `std::__wrap_iter`, a thin random-access/contiguous iterator wrapper used by containers and strings to expose pointer-like iterators while keeping implementation control over construction and conversions.

## Important APIs and Data Structures

- `template<class _Iter> class __wrap_iter` stores one `_Iter __i_`.
- Public iterator typedefs mirror `iterator_traits<_Iter>`, with `iterator_concept = contiguous_iterator_tag`.
- `base()` returns the wrapped iterator, and arithmetic/dereference/subscript operators forward to `__i_`.
- Friend comparison, ordering, difference, and addition operators compare or compute from `base()`.
- `__libcpp_is_contiguous_iterator<__wrap_iter<_It>>` marks every wrapper as contiguous.

## Control Flow

Constructors default-initialize or accept explicitly trusted wrapped iterators. Cross-type construction is SFINAE-gated on convertibility and assignability so mutable iterators can convert to const forms safely. Operators never add storage behavior; they forward directly to the underlying iterator and return wrapped results for arithmetic.

## Dependencies

The header depends on iterator traits, contiguous iterator tags, C++20 comparison categories, pointer helpers, type traits, and friend access from `basic_string`, `basic_string_view`, `vector`, `span`, and `array`.

## Integration Points

The type is an ABI-visible building block for container iterator APIs. Container classes are friends so they can construct wrappers from raw implementation iterators while user code only sees the public iterator surface.

## Risks

The contiguous-iterator trait is unconditional, so wrapping a non-contiguous iterator would misrepresent capabilities. Conversion constraints protect const-correctness, and friend access limits construction paths. Any change to comparison or `base()` semantics can break algorithms that optimize contiguous iterators.

## Test and Build Signals

Signals include successful libc++ iterator/container builds, constexpr iterator arithmetic tests, const/non-const conversion tests, C++20 three-way comparison coverage, and algorithm tests that require contiguous iterator recognition.
