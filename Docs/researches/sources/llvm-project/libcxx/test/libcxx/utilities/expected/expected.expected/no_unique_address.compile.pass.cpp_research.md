# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.expected/no_unique_address.compile.pass.cpp

## Purpose
This compile-only libc++ test verifies that `std::expected<T, E>` uses `[[no_unique_address]]` storage and tail-padding reuse for non-void value types. It checks concrete `sizeof` and `std::__datasizeof_v` properties for empty, padded, inherited, optional, and nested expected payloads.

## Important APIs/data structures
The test uses `std::expected<T, E>`, `std::optional<int>`, and the libc++ private trait `std::__datasizeof_v`. Local fixtures `Empty`, `A`, `B`, and `BoolWithPadding` model empty storage, ordinary object layout, polymorphic layout, and extreme alignment padding.

## Control flow
There is no runtime control flow. The file is a sequence of `static_assert`s that either compile or reject layout regressions at compile time.

## Dependencies
It includes `<__type_traits/datasizeof.h>`, `<expected>`, `<optional>`, and `<memory>`. The test is disabled before C++23 and expected to fail on MSVC because clang-cl and cl do not support the relevant attribute.

## Integration points
The file targets libc++'s internal `expected` object representation and the datasize computation used to reason about tail padding. It complements the void-specialization layout test in the same directory family.

## Risks
The checks are ABI- and implementation-layout-sensitive, so legitimate changes to libc++ storage policy or platform ABI can require updates. Use of private `std::__datasizeof_v` intentionally ties the test to libc++ internals.

## Test/build signals
Passing signal is successful compilation under supported C++23-or-newer configurations. Failure appears as a `static_assert` mismatch in object size or datasize, usually indicating lost tail-padding reuse or changed discriminator placement.
