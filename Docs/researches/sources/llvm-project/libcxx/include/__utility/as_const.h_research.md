# Research: sources/llvm-project/libcxx/include/__utility/as_const.h

## Purpose
Implements C++17 `std::as_const`, producing a const lvalue reference view of an lvalue.

## Important APIs/Data Structures
`as_const(T&) noexcept -> const T&` and deleted `as_const(const T&&)` prevent binding to temporaries.

## Control Flow
The lvalue overload returns its argument by const reference. The rvalue overload is deleted so accidental dangling const references are diagnosed.

## Dependencies
Only includes `__config`.

## Integration Points
Public `<utility>` helper used to force const overload selection without copying.

## Risks
Available only from C++17. The deleted rvalue overload is part of the safety contract and should not be weakened.

## Test/Build Signals
Compile/runtime tests should verify lvalue constification, no copy, noexcept, and compile failure for rvalues.
