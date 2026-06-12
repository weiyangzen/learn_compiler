# Research: sources/llvm-project/libsycl/src/exception.cpp

## Purpose
This file implements SYCL error category creation, `make_error_code`, and the basic `sycl::exception` methods.

## Important APIs/Data Structures
`detail::SYCLCategory` subclasses `std::error_category`. Public functions are `sycl_category`, `make_error_code`, the `exception` constructor/destructor, `code`, `category`, `what`, and `has_context`.

## Control Flow
`sycl_category` returns a function-local singleton. `make_error_code` wraps `sycl::errc` in that category. The exception constructor stores the message in a shared string and records the error code; accessors return stored values.

## Dependencies
The file includes libsycl config and exception headers. It relies on standard error-category and shared-string behavior through included exception definitions.

## Integration Points
Offload utilities, selectors, device partitioning, program manager, and USM allocation all construct `sycl::exception` objects that flow through this implementation.

## Risks
`SYCLCategory::message` is generic for all error codes, so detailed messages depend on exception `what()` strings provided by throw sites. `has_context` always returns false, meaning context-associated exceptions are not represented in this subset.

## Test/Build Signals
Runtime tests that expect specific exception text or categories would exercise this path. Existing listed tests mostly rely on no exception being thrown.
