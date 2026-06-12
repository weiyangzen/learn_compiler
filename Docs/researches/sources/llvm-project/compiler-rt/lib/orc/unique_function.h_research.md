# Research: sources/llvm-project/compiler-rt/lib/orc/unique_function.h

## Purpose
This header implements a minimal move-only type-erased callable wrapper for the ORC runtime, similar to `std::function` but able to hold move-only callables.

## Important APIs/Data Structures
The public template is `orc_rt::unique_function<RetT(ArgTs...)>`. Internally, `unique_function_detail::Callable` is an abstract base with virtual `call`, and `CallableImpl<CallableT, RetT, ArgTs...>` stores the concrete callable in a `std::unique_ptr`.

## Control Flow
Construction from a callable heap-allocates a `CallableImpl`. Move construction and move assignment transfer the `unique_ptr`. Invocation forwards parameters to the virtual `call`; bool conversion reports whether a callable is present.

## Dependencies
The header depends on `<memory>` and uses `std::move`, `std::forward`, and `std::make_unique` through available standard headers. It has no dependency on the wider LLVM ADT library.

## Integration Points
It supports ORC runtime callbacks where closures may own resources. The comment notes a future migration path to LLVM’s richer `unique_function` once required utility types are ported.

## Risks
Every callable allocation goes to the heap; there is no small-object optimization. Invoking an empty wrapper dereferences null. Copy operations are intentionally unavailable, and the implementation is not allocator-customizable.

## Test/Build Signals
`unique_function_test.cpp` covers move-only storage, moves, forwarding, copy counts, captures, and boolean conversion. Build failures would usually come from standard-library support or signature template issues.
