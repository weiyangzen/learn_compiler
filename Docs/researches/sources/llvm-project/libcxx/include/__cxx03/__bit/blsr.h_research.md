# Research: sources/llvm-project/libcxx/include/__cxx03/__bit/blsr.h

## Purpose
`blsr.h` provides an internal bit helper that clears the least significant set bit of an unsigned integer.

## Important APIs/Data Structures
The APIs are overloads of `__libcpp_blsr` for `unsigned`, `unsigned long`, and `unsigned long long`; each is equivalent to clearing the input's least significant set bit.

## Control Flow
Each overload computes `x ^ (x & -x)`, returning the input with its lowest one bit removed. There is no branching.

## Dependencies
It depends on libc++ config and unsigned arithmetic semantics.

## Integration Points
Sorting internals use this helper while walking bitsets of partition positions, and other bit algorithms can use it as a small primitive.

## Risks
The helper is intended for unsigned integer types; signed inputs would have undesirable overflow/sign behavior and should be rejected by static assertions or traits.

## Test/Build Signals
Build signals include instantiation for unsigned integer widths. Test signals include zero staying zero and representative bit patterns losing only their least significant set bit.
