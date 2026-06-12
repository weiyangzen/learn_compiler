# Research: sources/llvm-project/libcxx/include/__flat_map/sorted_equivalent.h

## Purpose

`sorted_equivalent.h` defines the C++23 tag type used to tell flat multi-containers that an input sequence is already sorted according to the comparator and may contain equivalent keys.

## Important APIs and Data Structures

- `struct sorted_equivalent_t` is an explicit tag type.
- `inline constexpr sorted_equivalent_t sorted_equivalent{}` is the public tag object.
- The definitions are only enabled for `_LIBCPP_STD_VER >= 23`.

## Control Flow

The header itself has no runtime control flow. Its value is in overload selection: constructors and insert operations receiving `sorted_equivalent_t` can bypass sorting and instead assert the semantic precondition that the supplied sequence is sorted.

## Dependencies

The only substantive dependency is `<__config>` for libc++ macros, namespace management, and the C++ standard-version gate.

## Integration Points

`flat_multimap` and `flat_multiset` include this tag to implement sorted-input constructors and insertion APIs. It also appears in class template argument deduction guides so that `sorted_equivalent` construction deduces the same flat multi-container type while selecting the faster pre-sorted path.

## Risks

The tag is a promise from the caller. If used with unsorted input and semantic assertions are disabled, downstream binary-search and merge logic can observe invalid ordering. Because the tag allows equivalent keys, it must not be confused with `sorted_unique_t`, which has a stricter no-duplicates contract.

## Test/Build Signals

Signals include C++23 availability, overload resolution for `sorted_equivalent` constructors and insertions, successful use with duplicate sorted keys, assertion failure in hardened/debug builds for unsorted input, and no accidental availability in pre-C++23 modes.
