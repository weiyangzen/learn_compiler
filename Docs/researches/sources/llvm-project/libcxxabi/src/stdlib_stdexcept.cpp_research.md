# Research: sources/llvm-project/libcxxabi/src/stdlib_stdexcept.cpp

## Purpose
`stdlib_stdexcept.cpp` provides out-of-line runtime definitions for standard `<stdexcept>` exception classes in libc++abi. It implements destructors and `what()` for the logic-error and runtime-error families using libc++'s reference-counted string storage.

## Important APIs/Data Structures
The implemented APIs are destructors for `std::logic_error`, `std::runtime_error`, `std::domain_error`, `std::invalid_argument`, `std::length_error`, `std::out_of_range`, `std::range_error`, `std::overflow_error`, and `std::underflow_error`, plus `std::logic_error::what()` and `std::runtime_error::what()`.

The important data member used here is the exception object's `__imp_`, whose `c_str()` method supplies the stored message. The file includes a `static_assert` that `std::__libcpp_refstring` has the same size as `const char *`, preserving the expected compact representation.

## Control Flow
The destructors are empty and `noexcept`. `logic_error::what()` and `runtime_error::what()` return `__imp_.c_str()`. Derived standard exceptions do not override `what()` here; they rely on their base-class behavior.

## Dependencies
The file includes `"stdexcept"`, `"new"`, `<cstdlib>`, `<cstring>`, `<cstdint>`, `<cstddef>`, and libc++ internal `"include/refstring.h"`. It depends on libc++'s `std::__libcpp_refstring` representation and on declarations of the standard exception classes.

## Integration Points
These definitions provide ABI-visible methods for exception classes declared by libc++. Throwing and catching `std::logic_error` or `std::runtime_error` derivatives relies on these virtual destructors and inherited `what()` implementations.

The file is tightly integrated with libc++'s exception object layout because it accesses `__imp_` and asserts the size of the reference string storage. It complements `stdlib_exception.cpp`, which supplies the base standard exception types.

## Risks
Any mismatch between libc++ headers and this compiled implementation can break object layout, especially around `__imp_` and `std::__libcpp_refstring`. Since the namespace is deliberately the plain `std` namespace, versioning or visibility changes must preserve ABI expectations.

Message lifetime and reference-string ownership are not visible in this file, so regressions in the referenced libc++ internals would surface here as incorrect `what()` pointers or lifetime bugs.

## Test/Build Signals
Build signals include the `static_assert` passing and successful linkage for programs that construct, throw, catch, and destroy `<stdexcept>` exceptions. Runtime signals include `what()` returning the constructor-provided message for `logic_error`, `runtime_error`, and all listed derived classes.

ABI tests should cover virtual destruction through base pointers and cross-library construction/destruction paths where libc++ headers and libc++abi objects must agree on layout.
