# Research: sources/llvm-project/libcxx/test/support/almost_satisfies_types.h

## Purpose
Provides negative concept/archetype types that almost satisfy iterator, range, predicate, sentinel, permutable, and comparator requirements, for testing constraint boundaries.

## Important APIs/Data Structures
Defines `UncheckedRange`, many iterator-like classes missing one required concept property, sentinel variants, predicate failures, permutable failures, random-access failures, and `ComparatorNotCopyable`. Static assertions document exactly which concepts each type satisfies or fails.

## Control Flow
The file has no executable flow. Types declare just enough operations to participate in concept checks, and `static_assert`s validate the intended concept matrix at inclusion time.

## Dependencies
Depends on `<functional>`, `<iterator>`, `<ranges>`, and `test_iterators.h`.

## Integration Points
Used by ranges/algorithm tests that need precise "almost valid" inputs to verify constraints reject the correct requirement.

## Risks
Standard concept wording or iterator helper changes can invalidate the static assertion matrix. Many functions are declared but not defined because the types are intended for compile-time checking only.

## Test/Build Signals
Header-only support. Successful compilation confirms all concept expectations still match the library implementation.
