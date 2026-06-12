# Research: sources/llvm-project/libsycl/include/sycl/__impl/exception.hpp

## Purpose
Declares SYCL error codes, exception type, and asynchronous exception list.

## Important APIs/Data Structures
Defines `enum class errc`, `make_error_code`, `sycl_category`, `class exception` with constructors/code/category/what/has_context, `class exception_list` iterable container, and `std::is_error_code_enum` specialization.

## Control Flow
Runtime code creates `std::error_code` values and `sycl::exception` objects; async handlers receive `exception_list` and iterate stored `std::exception_ptr`s.

## Dependencies
Direct includes/imports: sycl/__impl/detail/config.hpp, exception, memory, string, system_error, type_traits, vector. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Error-code category stability affects comparisons. `exception::what` lifetime relies on shared message storage.

## Test/Build Signals
Compile/link signal from exception constructors and `exception_list` methods; runtime signal through thrown SYCL errors.
