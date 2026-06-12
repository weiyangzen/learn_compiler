# Research: sources/llvm-project/lldb/include/lldb/Utility/NonNullSharedPtr.h

## Purpose
`NonNullSharedPtr` wraps `std::shared_ptr` while enforcing a non-null invariant at construction and by deleting reset operations. It lets APIs encode "shared ownership and never null" in the type system.

## Important APIs/Data Structures
`template <typename T> class NonNullSharedPtr` privately derives from `std::shared_ptr<T>`. It exposes selected base operations such as dereference, arrow, `get`, `use_count`, and boolean conversion. Constructors assert non-null input, `swap` is supported, and `reset` overloads are deleted. A free `swap` overload is provided.

## Control Flow
Callers construct the wrapper from a valid shared pointer, pass it by value or move it like a shared pointer, and use pointer-like operations. Because reset is unavailable, the managed pointer cannot be intentionally cleared through this API after construction.

## Dependencies
The header depends on standard assert, memory, and utility headers.

## Integration Points
This utility fits APIs where null shared pointers would otherwise require repetitive checks or create invalid object states. It can be used in ownership graphs that still need normal shared pointer reference counting.

## Risks
The invariant is enforced with assertions, so release builds may not catch construction from null unless the constructor logic also prevents it elsewhere. Private inheritance intentionally limits the shared pointer API, which can surprise callers expecting full compatibility. Cycles remain possible because ownership semantics are still shared ownership.

## Test/Build Signals
Tests should cover construction, moves/copies, swap, pointer access, deleted reset compile behavior, and debug assertion behavior for null input.
