# Research: sources/gcc/libstdc++-v3/src/c++11/cxx11-stdexcept.cc

## Purpose
This file defines the new-ABI constructors for the standard exception hierarchy while storing messages in the older untagged COW string representation used by the existing exception layout. It is a dual-ABI compatibility layer for `<stdexcept>`.

## Important APIs/Data Structures
It defines `logic_error`, `runtime_error`, and all their standard derived constructors taking `const string&`. It also defines `__cow_string::__cow_string(const string&)`, which converts from new-ABI `std::string` to the classic internal form by copying `c_str()` and `length()`.

## Control Flow
Every constructor is simple delegation: base exceptions store `_M_msg(__arg)`, derived exceptions forward to those base constructors, and the conversion constructor builds a COW string from raw character data. There is no runtime branching beyond the compile-time dual-ABI guard.

## Dependencies
The file forces `_GLIBCXX_USE_CXX11_ABI 1`, includes `<stdexcept>`, and requires `_GLIBCXX_USE_DUAL_ABI`. It relies on the exception object layout already declaring `_M_msg` in terms of the classic string representation.

## Integration Points
These constructors are called whenever user code throws standard exceptions with a new-ABI `std::string` message. They preserve binary compatibility for exception objects while allowing the public constructor signatures to use the C++11 ABI string type.

## Risks
Message storage spans ABI boundaries, so correctness depends on the conversion constructor staying consistent with the underlying classic string representation. If exception layout or string bridge types change, user-visible exception text becomes a compatibility hazard.

## Test/Build Signals
Dual-ABI builds are required. Good verification includes constructing and throwing each exception type with `std::__cxx11::string`, then checking that `what()` remains stable across shared-library boundaries.
