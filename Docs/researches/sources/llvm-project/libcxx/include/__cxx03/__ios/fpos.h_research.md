# Research: sources/llvm-project/libcxx/include/__cxx03/__ios/fpos.h

## Purpose
Defines `std::fpos<StateT>`, the stream-position object that combines a byte offset with an encoding conversion state.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `_LIBCPP_TEMPLATE_VIS`, `__off_`, `state`, `__t`, `streamoff`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
`fpos` stores a stream offset and conversion state, then implements offset arithmetic, equality, conversion back to `streamoff`, and state accessors inline.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__fwd/ios.h>`.

## Integration Points
Used by stream buffers and character traits to represent positions across file offsets and multibyte conversion states.

## Risks
Stream position is ABI-facing. Layout, `streamoff` width, and preservation of conversion state across seeks affect all stream buffer implementations.

## Test/Build Signals
Compile stream headers and run seek/position tests involving stateful encodings and arithmetic on `fpos` values.
