# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_type_traits.cpp

## Purpose
`sanitizer_type_traits.cpp` provides out-of-class definitions for the static boolean members declared in the lightweight sanitizer type-traits header.

## Important APIs/Data Structures
It defines `const bool true_type::value` and `const bool false_type::value` in namespace `__sanitizer`.

## Control Flow
There is no runtime control flow. The translation unit satisfies linkage for code that odr-uses the static `value` members rather than using them purely as compile-time constants.

## Dependencies
It depends only on `sanitizer_type_traits.h` and the sanitizer namespace.

## Integration Points
The object links into sanitizer_common so sanitizer runtime code can use local traits without depending on system C++ standard library headers.

## Risks
The file is intentionally small, but removing it can introduce link failures in older language modes or with odr-use patterns. Any namespace or type-name drift must stay synchronized with the header.

## Test/Build Signals
Successful sanitizer_common linkage is the main signal. Trait users should compile and link without pulling in `<type_traits>`.
