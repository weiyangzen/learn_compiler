# Research: sources/gcc/libstdc++-v3/include/ext/type_traits.h

## Purpose
This header provides GNU extension metaprogramming utilities that predate or supplement standard type traits. It supports conditional type selection, enable-if style SFINAE, integer signedness mapping, null-pointer detection, and arithmetic promotion logic used elsewhere in libstdc++.

## Important APIs/data structures
- `__enable_if` and `__conditional_type`
- `__add_unsigned` and `__remove_unsigned` with explicit integral specializations
- `__is_null_pointer`
- Promotion helpers: `__promote`, `__promote_2`, `__promote_3`, `__promote_4`, and in newer modes `__promoted_t`

## Control flow
All logic is compile-time. Traits either expose nested `__type` members or intentionally omit them so SFINAE can reject invalid instantiations. Numeric promotion uses either fold-expression-based alias templates or older `__typeof__` expressions depending on language support.

## Dependencies
It depends on `<bits/cpp_type_traits.h>` and configuration macros from `<bits/c++config.h>`. The header also references floating-point extension types such as `_Float16`, `_Float128`, and `__bfloat16_t` when the toolchain advertises them.

## Integration points
Other libstdc++ internals use these traits for overload constraints, numeric type deduction in `<complex>` and `<cmath>`, pointer/null checks, and legacy metaprogramming in extension headers like `pod_char_traits.h` and `typelist.h`.

## Risks
This is compatibility infrastructure, so the main risk is divergence from modern standard traits or platform-specific fundamental types. Some templates are declared but intentionally undefined for unsupported types like `bool` and `wchar_t` in the signedness mappers, which can surprise generic code if misused.

## Test/build signals
Compile-time assertions are the primary signal: signed/unsigned mappings, null-pointer detection, and promotion results across integer and floating-point combinations. Toolchain-conditional floating-point specializations are especially important build coverage points.
