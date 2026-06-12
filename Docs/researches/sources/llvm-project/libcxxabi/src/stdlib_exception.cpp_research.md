# Research: sources/llvm-project/libcxxabi/src/stdlib_exception.cpp

## Purpose
`stdlib_exception.cpp` provides libc++abi definitions for standard exception classes from `<exception>` and `<new>` that are part of the low-level runtime surface. It defines destructors and `what()` messages for `std::exception`, `std::bad_exception`, `std::bad_alloc`, and `std::bad_array_new_length`.

## Important APIs/Data Structures
The implemented APIs are `std::exception::~exception()`, `std::exception::what()`, `std::bad_exception::~bad_exception()`, `std::bad_exception::what()`, `std::bad_alloc::bad_alloc()`, `std::bad_alloc::~bad_alloc()`, `std::bad_alloc::what()`, `std::bad_array_new_length::bad_array_new_length()`, `std::bad_array_new_length::~bad_array_new_length()`, and `std::bad_array_new_length::what()`.

No additional data structures are introduced. The classes themselves are standard-library exception types declared by the included headers.

## Control Flow
All functions are trivial. Constructors and destructors have empty bodies and are marked `noexcept` where required by the declarations. Each `what()` returns a static string literal naming the exception category.

## Dependencies
The file includes `<new>` and `<exception>`. It depends on the standard declarations of these exception classes and on ABI linkage expectations for out-of-line virtual destructors and `what()` implementations.

## Integration Points
The definitions provide runtime symbols used by code that throws, catches, deletes, or calls `what()` on these standard exception objects. `std::bad_alloc` integrates directly with allocation failure behavior from `stdlib_new_delete.cpp`, where throwing allocation operators construct `std::bad_alloc`.

`std::bad_exception` integrates with exception-handling machinery that may substitute it during unexpected exception handling paths in ABI-compatible configurations.

## Risks
Because these are standard exception runtime symbols, signature, namespace, and exception-specification mismatches would cause ABI or link failures. The returned message text is observable by users and tests, though it is less structurally important than symbol presence and virtual dispatch correctness.

The implementation is intentionally small; risk mainly comes from build configuration mismatch between libc++, libc++abi, and compiler headers.

## Test/Build Signals
Build signals include successful linkage of programs that use `<exception>` and `<new>` with libc++abi. Runtime signals include `what()` returning non-null stable strings for `std::exception`, `std::bad_exception`, `std::bad_alloc`, and `std::bad_array_new_length`.

Allocation failure tests should verify that throwing `operator new` paths produce `std::bad_alloc`, and array allocation length tests should observe `std::bad_array_new_length` where the compiler/runtime route uses that exception.
