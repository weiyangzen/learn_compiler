# Research: sources/llvm-project/libcxx/src/valarray.cpp

## Purpose
Provides `valarray<size_t>` ABI instantiations and implements `std::gslice` index expansion.

## Important APIs/Data Structures
Defines selected `valarray<size_t>` explicit instantiations and `gslice::__init(size_t)`. `gslice` uses `__size_`, `__stride_`, and flattened index storage `__1d_`.

## Control Flow
`__init` computes the product of dimension sizes, resizes the flattened index array, seeds the start index, and advances multidimensional counters from the last dimension backward, adding strides and rewinding lower dimensions.

## Dependencies
Depends on `<valarray>`.

## Integration Points
Backs `<valarray>` generalized slicing that maps multidimensional slice coordinates to one-dimensional indices.

## Risks
Dimension product overflow, empty dimension vectors, stride arithmetic overflow, and multidimensional carry logic can affect correctness.

## Test/Build Signals
Signals include valarray gslice tests for empty, one-dimensional, multidimensional, non-unit stride, large sizes, and ABI instantiation coverage.
