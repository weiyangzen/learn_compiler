# Research: sources/gcc/libstdc++-v3/libsupc++/nested_exception.h

## Purpose
Declares `std::nested_exception`, `throw_with_nested`, and `rethrow_if_nested`, which let code wrap one exception inside another without losing the original failure.

## Important APIs/Data Structures
Key exported or locally significant symbols are _GLIBCXX_VISIBILITY, rethrow_nested, nested_ptr, _Nested_exception, __throw_with_nested_impl, throw_with_nested, __rethrow_if_nested_impl, rethrow_if_nested. Visible dependencies include <bits/c++0x_warning.h>, <bits/move.h>, <bits/exception_ptr.h>, with important configuration macros such as _GLIBCXX_NESTED_EXCEPTION_H. The main public types are `std::nested_exception` and the internal wrapper template `_Nested_exception<_Except>`, which combines a thrown type with stored `exception_ptr` state.

## Control Flow
Constructing `nested_exception` captures `current_exception()`. `throw_with_nested` conditionally wraps a throwable in `_Nested_exception`, while `rethrow_if_nested` uses compile-time traits and, when possible, `dynamic_cast` to decide whether to rethrow a stored nested exception.

## Dependencies
Direct includes are <bits/c++0x_warning.h>, <bits/move.h>, <bits/exception_ptr.h>.

## Integration Points
This header integrates with the public exception API and depends on `exception_ptr` capture/rethrow support for its storage model.

## Risks
The file is small, but many of these runtime units are ABI-sensitive and can fail in nonlocal ways if signatures, layouts, or compile-time configuration assumptions change.

## Test/Build Signals
Successful `libsupc++` compilation and targeted runtime coverage of the corresponding language feature are the primary validation signals.
