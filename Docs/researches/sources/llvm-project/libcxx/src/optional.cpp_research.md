# Research: sources/llvm-project/libcxx/src/optional.cpp

## Purpose
This file supplies out-of-line exception type definitions for `std::optional`, primarily `std::bad_optional_access`, plus an ABI-preserving experimental exception definition for older header availability versions.

## Important APIs/data structures
The main public type is `std::bad_optional_access`; this file defines its destructor and `what()` message. For `_LIBCPP_AVAILABILITY_MINIMUM_HEADER_VERSION < 7`, it also defines an exported `std::experimental::bad_optional_access` class derived from `std::logic_error` with an out-of-line virtual destructor.

## Control flow
The standard exception destructor is defaulted out-of-line, and `what()` returns the stable string `"bad_optional_access"`. The experimental compatibility block is compiled only for older availability headers and exists even though the type is no longer declared in current headers.

## Dependencies
The file depends on `<optional>`, `<stdexcept>`, and `<__config>` for availability and ABI annotation macros. The experimental block depends on `std::logic_error`.

## Integration points
`optional::value()` throws `bad_optional_access` when called on an empty optional. The out-of-line destructor and `what()` provide stable ABI and RTTI/vtable anchoring for users catching the exception across library boundaries.

## Risks
Changing the `what()` string may affect tests and user diagnostics. Removing the experimental compatibility type for old deployments would break ABI. The standard and experimental exception types are distinct; confusing them could alter catch behavior.

## Test/build signals
Signals include optional value-on-empty throw tests, exception `what()` tests, RTTI/catch tests across shared-library boundaries, and availability-version builds that check the experimental compatibility destructor symbol.
