# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.void/no_unique_address.compile.pass.cpp

## Purpose
This compile-only test verifies `[[no_unique_address]]` layout optimization for `std::expected<void, E>`. It checks that the discriminator can reuse tail padding where possible and that object sizes stay compact for representative error types.

## Important APIs/data structures
The test uses `std::expected<void, E>`, `std::optional<int>`, and libc++ private `std::__datasizeof_v`. Fixtures `Empty`, `A`, `B`, and `BoolWithPadding` model empty, plain, polymorphic, and highly aligned error storage.

## Control flow
The file has no runtime flow. All validation is performed by `static_assert` on `sizeof` and datasize values, including nested `expected<void, ...>` cases.

## Dependencies
It includes `<__type_traits/datasizeof.h>`, `<expected>`, `<optional>`, and `<memory>`. It is C++23-only and XFAILs on MSVC because of `[[no_unique_address]]` support limitations.

## Integration points
The test targets the void specialization's storage layout and mirrors the non-void layout test. It is closely coupled to libc++'s internal datasize trait and ABI layout strategy.

## Risks
The expected sizes are platform- and implementation-sensitive. Changes to discriminator representation, padding reuse, or private datasize computation will require coordinated test updates.

## Test/build signals
Passing signal is successful compilation. A static assertion failure usually points to changed storage size, lost padding reuse, or altered nested expected layout.
