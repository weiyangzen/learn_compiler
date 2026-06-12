# Research: sources/llvm-project/libcxx/test/std/ranges/range.utility/range.subrange/ctor.range_size.pass.cpp

## Purpose
This test validates constructing `std::ranges::subrange` from a range and explicit size. It covers borrowed ranges whose sentinel may not support size computation directly.

## Important APIs/Data Structures
The main API is `subrange(R&&, size)`. `types.h` supplies borrowed ranges with same and different sentinel types, including ranges with a `size()` member.

## Control Flow
The test constructs subranges with explicit sizes, then checks begin/end and `size()`. It also verifies that invalid range or size combinations are rejected by constraints.

## Dependencies
It depends on `<ranges>`, assertions, and `types.h`. Borrowed-range enablement and range begin/end CPOs drive construction.

## Integration Points
This constructor supports algorithms that know a range length independently and want a sized subrange. It interacts with range-size aliases and borrowed-range safety.

## Risks
Incorrectly ignoring explicit size or permitting non-borrowed temporaries can introduce logical or lifetime bugs. Different-sentinel ranges are the important edge case.

## Test/Build Signals
Successful compilation and runtime checks indicate correct constructor behavior. Failures localize to range-size constructor constraints or size storage.
