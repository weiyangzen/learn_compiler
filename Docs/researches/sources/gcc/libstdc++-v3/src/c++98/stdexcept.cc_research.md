# Research: sources/gcc/libstdc++-v3/src/c++98/stdexcept.cc

## Purpose
This file implements the classic-ABI standard exception classes from `<stdexcept>`, storing message text in legacy `std::string`.

## Important APIs/Data Structures
- Constructors/destructors and `what()` for `logic_error` and `runtime_error`
- Derived exception constructors/destructors for `domain_error`, `invalid_argument`, `length_error`, `out_of_range`, `range_error`, `overflow_error`, `underflow_error`
- Member `_M_msg`

## Control Flow
Behavior is straightforward:
1. Base constructors store the provided message string.
2. `what()` returns `_M_msg.c_str()`.
3. Derived classes forward to their respective base constructors.

## Dependencies
- `_GLIBCXX_USE_CXX11_ABI 0`
- `<string>`
- `<stdexcept>`

## Integration Points
- Supplies the out-of-line exception definitions used throughout libstdc++ and by user code linking against the classic ABI.

## Risks
- Low algorithmic risk, but ABI sensitivity is high because exception layout and `what()` storage must remain stable.

## Test/Build Signals
- Relevant checks: message preservation through `what()`, derived/base catch behavior, and ABI compatibility for thrown exceptions.
