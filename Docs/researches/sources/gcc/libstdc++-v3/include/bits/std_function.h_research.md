# Research: sources/gcc/libstdc++-v3/include/bits/std_function.h

## Purpose

This header is the core implementation of `std::function`. It provides the type-erased callable wrapper, the associated exception type `bad_function_call`, and the internal storage/manager machinery used to copy, move, destroy, inspect, and invoke arbitrary callable targets with a fixed signature.

## Important APIs/data structures

- `class bad_function_call` is the user-visible exception thrown when invoking an empty `std::function`.
- `union _Nocopy_types` defines the maximum inline storage and alignment envelope used for the small-object optimization.
- `union [[gnu::may_alias]] _Any_data` is the raw type-erased storage buffer and accessor mechanism for either inline objects or heap pointers.
- `_Manager_operation` enumerates the manager protocol: `__get_type_info`, `__get_functor_ptr`, `__clone_functor`, and `__destroy_functor`.
- `_Function_base` owns `_M_functor` and `_M_manager`, and its nested `_Base_manager<_Functor>` decides whether a functor is stored locally or on the heap.
- `_Function_handler<_Res(_ArgTypes...), _Functor>` extends the base manager with an `_M_invoke` adapter that calls `std::__invoke_r`.
- `function<_Res(_ArgTypes...)>` is the public wrapper specialization holding an additional `_M_invoker` function pointer for dispatch.
- Deduction-guide helpers at the end infer signatures from function pointers and callable `operator()` members.

## Control flow

Construction is the main control path:

1. The templated constructor checks that the incoming callable is invocable with the requested signature and that the decayed target is copy-constructible.
2. `_Base_manager` decides whether the callable fits local storage using `__is_location_invariant`, size, and alignment tests.
3. The target is either placement-new constructed into `_Any_data` or heap-allocated and stored as a pointer.
4. `_M_invoker` is set to the handler’s `_M_invoke`, and `_M_manager` is set to the handler’s manager trampoline.

Invocation is simple: `operator()` first checks `_M_empty()`, throws `__throw_bad_function_call()` if empty, and otherwise calls `_M_invoker(_M_functor, ...)`. Copying clones through the manager protocol; destruction routes back through `_M_manager(..., __destroy_functor)`. Introspection APIs such as `target_type()` and `target<T>()` also go through the same manager protocol to recover RTTI or a typed pointer.

## Dependencies

- `<new>` for placement new.
- `<typeinfo>` for RTTI-based `target_type`.
- `bits/invoke.h` for `std::__invoke_r`.
- `bits/refwrap.h` for `reference_wrapper` handling and legacy unary/binary function base adaptation.
- `bits/functexcept.h` for `__throw_bad_function_call`.

## Integration points

- This file backs `<functional>` and defines a central STL vocabulary type used by algorithms, callbacks, async facilities, and user APIs.
- It integrates with RTTI when available; `target_type()` returns `typeid(void)` when empty or when RTTI support is absent.
- Variant integration is explicit: `std::function` is marked as a never-valueless alternative for `std::variant` strong exception safety.
- The move/copy semantics and small-object optimization influence ABI and performance characteristics across the library.

## Risks

- Type erasure relies on raw storage, explicit lifetime management, and function-pointer trampolines; subtle mistakes would become memory-safety or exception-safety bugs.
- The local-storage predicate is performance-critical and ABI-sensitive. A change there affects allocation behavior and potentially codegen expectations.
- RTTI and non-RTTI builds follow slightly different introspection paths, which can hide configuration-specific regressions.
- `target<T>()` correctness depends on the manager pointer identity and `typeid` checks staying aligned with how callables are decayed and stored.
- Because `std::function` requires copyable targets, accidental changes to constructor constraints could accept unsupported move-only callables.

## Test/build signals

- Compile-time signal: the header depends on C++11 or later and uses newer optional language features conditionally for deduction guides and static call operator support.
- Behavioral signal: tests should cover empty invocation, copy/move semantics, reference-wrapped targets, member pointers, null function pointers, RTTI-based `target<T>()`, and noexcept construction cases.
- Performance/build signal: small-object versus heap allocation behavior is an important non-functional property and should remain stable for representative trivial functors.
