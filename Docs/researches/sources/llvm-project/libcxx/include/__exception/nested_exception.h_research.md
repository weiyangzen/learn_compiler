# Research: sources/llvm-project/libcxx/include/__exception/nested_exception.h

## Purpose
This header implements the standard nested exception facility, allowing an exception object to carry an `exception_ptr` to the currently handled exception.

## Important APIs/Data Structures
It defines `std::nested_exception`, helper wrapper `__nested<T>`, `throw_with_nested`, and `rethrow_if_nested`. `nested_exception` stores an `exception_ptr` and exposes `rethrow_nested()` plus `nested_ptr()`.

## Control Flow
When exceptions are enabled, `throw_with_nested` decays the thrown type, requires copy constructibility, and wraps class, non-final, non-already-nested types in `__nested<T>`. Other types are thrown directly. `rethrow_if_nested` uses SFINAE and `dynamic_cast` only when the input type can be polymorphically tested for `nested_exception`.

## Dependencies
It depends on `exception_ptr`, `addressof`, forwarding, and type traits for class/final/base/polymorphic/convertibility checks.

## Integration Points
It builds on `current_exception` capture and `rethrow_exception`, and is consumed by code that chains failures across abstraction layers.

## Risks
The no-exceptions path currently only discards input with a FIXME rather than aborting. Dynamic-cast availability depends on polymorphic types and RTTI-compatible builds.

## Test/Build Signals
Tests should cover wrapping class exceptions, preserving already nested exceptions, final classes, non-class throws, `rethrow_if_nested`, and no-exceptions configuration behavior.
