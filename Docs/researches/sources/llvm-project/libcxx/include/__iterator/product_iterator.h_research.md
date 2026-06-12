# Research: sources/llvm-project/libcxx/include/__iterator/product_iterator.h

## Purpose
Defines internal detection traits for product iterators, whose logical element is composed from multiple underlying iterators.

## Important APIs/Data Structures
Provides `__product_iterator_traits` customization shape, `__is_product_iterator`, `__is_product_iterator_of_size`, and `__nth_iterator` alias.

## Control Flow
No runtime flow; SFINAE detects whether a type has a `__product_iterator_traits` specialization and whether it reports a requested size, then extracts the Nth component iterator.

## Dependencies
Uses size_t, enable_if, integral_constant, and void_t. Observed includes in this header: `__config`, `__cstddef/size_t.h`, `__type_traits/enable_if.h`, `__type_traits/integral_constant.h`, `__utility/declval.h`.

## Integration Points
Supports composite iterator facilities such as flat container iterators that traverse multiple parallel storage sequences.

## Risks
Trait specialization is an internal contract; mismatched `__size` or `__nth_iterator` definitions break downstream algorithms at compile time.

## Test/Build Signals
Compile custom product iterator trait specializations, size matching/mismatching checks, nth iterator extraction, and non-product negative cases.
