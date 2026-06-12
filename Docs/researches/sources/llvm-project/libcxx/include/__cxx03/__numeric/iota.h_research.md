# Research: sources/llvm-project/libcxx/include/__cxx03/__numeric/iota.h

## Purpose
Implements `std::iota`, filling a forward range with sequentially incremented values.

## Important APIs/Data Structures
`iota(ForwardIterator first, ForwardIterator last, T value)` is the only algorithm API.

## Control Flow
The algorithm walks `[first,last)`, assigns the current value to each output element, then pre-increments the local value for the next position.

## Dependencies
Depends on `__config`; the iterator and value types provide assignment and increment behavior.

## Integration Points
Exposed through `<numeric>` and commonly used to initialize containers, index arrays, and test data.

## Risks
Increment semantics are entirely provided by `T`; overflow or custom increment side effects are not guarded. The range must be writable.

## Test/Build Signals
Build signals are instantiation with mutable forward iterators and incrementable values. Test signals include empty ranges, integral sequences, custom incrementable types, proxy output iterators, and overflow-adjacent behavior left to the type.
