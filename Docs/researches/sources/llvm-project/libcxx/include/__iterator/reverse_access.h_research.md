# Research: sources/llvm-project/libcxx/include/__iterator/reverse_access.h

## Purpose
Provides `rbegin`, `rend`, `crbegin`, and `crend` helpers for containers, arrays, and initializer lists.

## Important APIs/Data Structures
Defines overloads returning reverse iterators for arrays and initializer lists plus member-forwarding overloads for containers; const helpers call `rbegin/rend` on const references.

## Control Flow
Array overloads construct `reverse_iterator` from array end/begin pointers. Container overloads call `.rbegin()`/`.rend()`. Const helpers delegate through `std::rbegin/rend`.

## Dependencies
Uses `reverse_iterator`, initializer_list, size_t, and config macros. Observed includes in this header: `__config`, `__iterator/reverse_iterator.h`, `initializer_list`.

## Integration Points
Complements begin/end access utilities and supports reverse traversal in algorithms and user code.

## Risks
Const helper recursion must resolve to the correct overload. Initializer-list reverse iterators share initializer-list lifetime limitations.

## Test/Build Signals
Cover arrays, const containers, initializer_list, custom containers with rbegin/rend, constexpr use, and wide standard-mode availability.
