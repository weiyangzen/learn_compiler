# Research: sources/llvm-project/libcxx/include/__ranges/enable_borrowed_range.h

## Purpose
Defines the `std::ranges::enable_borrowed_range` customization variable template.

## Important APIs/Data Structures
`template <class> inline constexpr bool enable_borrowed_range = false;` is available in namespace `std::ranges` for C++20 and later.

## Control Flow
There is no runtime control flow. Range types specialize this variable to opt into borrowed-range behavior.

## Dependencies
Uses libc++ configuration only. The header is intentionally small to avoid pulling the full ranges library into types such as `span` and `string_view`.

## Integration Points
`ranges::borrowed_range`, `ranges::begin`, `ranges::end`, and many views use this variable to decide whether iterators from rvalue ranges may safely escape.

## Risks
Incorrect specializations can cause dangling iterators or overly conservative rejection. Because the default is false, new view types must explicitly propagate or opt in when safe.

## Test/Build Signals
Compile tests should verify default false, known specializations in dependent view headers, and behavior of borrowed versus non-borrowed rvalues through range CPOs and algorithms.
