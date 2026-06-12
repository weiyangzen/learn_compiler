# Research: sources/llvm-project/libcxx/src/any.cpp

## Purpose
Defines the out-of-line `bad_any_cast::what()` diagnostic for both the standard and experimental any implementations.

## Important APIs/Data Structures
`std::bad_any_cast::what()` and, under minimum header-version availability, `std::experimental::bad_any_cast::what()` return stable string literals.

## Control Flow
The file opens the relevant namespaces and provides tiny exported exception member definitions.

## Dependencies
Depends on `<any>`, `__config`, ABI export annotations, and experimental namespace availability macros. Direct includes observed in the file include `any`, `__config`. Notable gates/macros include `_LIBCPP_AVAILABILITY_MINIMUM_HEADER_VERSION`, `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_LFTS`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_LFTS`, `_LIBCPP_EXPORTED_FROM_ABI`.

## Integration Points
Supplies the ABI symbol used when failed `any_cast` operations throw.

## Risks
Diagnostic string changes can affect tests that assert `what()` text; namespace/availability gates must track headers.

## Test/Build Signals
Exception/any tests and symbol checks cover these definitions.
