# Research: sources/llvm-project/libcxx/include/__iterator/access.h

## Purpose
Provides classic and C++20 ranges access functions for `begin`, `end`, `cbegin`, `cend`, and their ranges CPO counterparts.

## Important APIs/Data Structures
Classic overloads handle containers, arrays, and initializer lists. In C++20, `ranges::__begin` and `ranges::__end` objects implement CPO dispatch with member, unqualified ADL, array, and sentinel-aware constraints.

## Control Flow
Classic functions directly call members or array decay. Ranges CPOs first reject incomplete/invalid array cases, then select member `begin/end` when available, otherwise ADL `begin/end`, and for bounded arrays return raw pointers.

## Dependencies
Uses `__iterator/concepts.h`, `__iterator/iterator_traits.h`, `__type_traits` helpers, initializer_list, and CPO plumbing from `__concepts/class_or_enum.h` and `__utility/forward.h`. Observed includes in this header: `__config`, `__cstddef/size_t.h`. Feature/availability gates observed: C++03 compatibility.

## Integration Points
Forms the foundation for ranges algorithms, range adaptors, and headers that need standard range access without including full `<iterator>`.

## Risks
Dispatch ordering and poison-pill ADL blocking are sensitive; changes can alter overload resolution or admit non-range types. Incomplete array handling is a conformance risk.

## Test/Build Signals
Compile in C++11 through C++20 modes. Exercise containers with member access, arrays, initializer_list, ADL-only ranges, disabled/incomplete arrays, noexcept propagation, and `ranges::begin/end` concept constraints.
