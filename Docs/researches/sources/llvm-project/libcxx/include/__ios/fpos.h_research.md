# Research: sources/llvm-project/libcxx/include/__ios/fpos.h

## Purpose
Defines `std::fpos<StateT>`, the stream position value object that combines a byte offset with conversion state for iostream positioning.

## Important APIs/Data Structures
Public API includes the `fpos(streamoff)` constructor, conversion to `streamoff`, `state()` getter/setter, arithmetic with `streamoff`, subtraction between positions, and equality/inequality operators. Data members are `StateT __st_` and `streamoff __off_`.

## Control Flow
Operations are simple value arithmetic: construction stores an initial offset, `operator+=` and `operator-=` mutate the offset, `operator+` and `operator-` produce adjusted copies, position subtraction returns offset difference, and comparisons compare offsets only.

## Dependencies
Includes `__fwd/ios.h` for `streamoff` and namespace/export configuration from `__config`. Observed includes in this header: `__config`, `__fwd/ios.h`.

## Integration Points
Consumed by stream buffer and iostream layers as `pos_type` for character traits and file/string stream seek/tell APIs.

## Risks
Changing the value semantics or comparing state as well as offset would affect standard iostream behavior. The implicit conversion to `streamoff` is part of the legacy interface and can affect overload resolution.

## Test/Build Signals
Build signal is successful inclusion through ios headers. Tests should cover default and offset construction, state round-tripping, arithmetic, comparison, offset subtraction, and use as char-traits `pos_type` in stream seek/tell scenarios.
