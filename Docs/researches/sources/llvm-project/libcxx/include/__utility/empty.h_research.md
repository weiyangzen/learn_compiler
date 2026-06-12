# Research: sources/llvm-project/libcxx/include/__utility/empty.h

## Purpose
Provides a named empty struct for internal storage and tag-dispatch needs.

## Important APIs/Data Structures
`struct __empty {}` has no data members or operations.

## Control Flow
No control flow; the type participates in layout, inheritance, or overload selection as a zero-state marker.

## Dependencies
Only includes `__config`.

## Integration Points
Useful for empty-base optimization or placeholder template parameters in libc++ internals.

## Risks
Adding members or constructors could change ABI/layout assumptions. It should remain a trivial empty type.

## Test/Build Signals
Build signals are indirect through users that rely on empty/trivial properties; static assertions can check emptiness and triviality.
