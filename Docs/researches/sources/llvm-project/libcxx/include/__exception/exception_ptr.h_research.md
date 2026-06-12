# Research: sources/llvm-project/libcxx/include/__exception/exception_ptr.h

## Purpose
This header declares and partly implements `std::exception_ptr`, `current_exception`, `rethrow_exception`, and `make_exception_ptr`, abstracting over Itanium-style and Microsoft exception ABIs.

## Important APIs/Data Structures
Non-Microsoft ABI `exception_ptr` stores one native pointer and supports copy/move, bool conversion, equality, swap, and friend access for current/rethrow operations. Microsoft ABI uses a two-pointer layout with exported operations. Helper templates create exception pointers either by direct `__cxa_allocate_exception`/`__cxa_init_primary_exception` or by throwing and catching.

## Control Flow
The non-Microsoft path uses direct primary-exception initialization only when exceptions, RTTI, and availability macros permit it; pointer types intentionally fall back to throw/catch for Objective-C exception behavior. Without exceptions, `make_exception_ptr` aborts. Microsoft ABI delegates to `__copy_exception_ptr` and compiler built-in `__GetExceptionInfo`.

## Dependencies
It depends on exception operations, `nullptr_t`, size traits, placement construction/destruction, type traits, `move`, `swap`, verbose abort, and `<typeinfo>`.

## Integration Points
`nested_exception`, `throw_with_nested`, and user exception capture all rely on this ABI boundary.

## Risks
ABI mismatches, missing RTTI, unavailable `__cxa_init_primary_exception`, or Objective-C pointer exception handling can change behavior. No-exceptions mode is deliberately aborting for creation.

## Test/Build Signals
Test copy/move lifetime, `current_exception`, rethrow, `make_exception_ptr` for object and pointer types, Microsoft ABI builds, RTTI-disabled fallback, and no-exceptions abort diagnostics.
