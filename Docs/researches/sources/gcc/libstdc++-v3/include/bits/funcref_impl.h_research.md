# Research: sources/gcc/libstdc++-v3/include/bits/funcref_impl.h

## Purpose
`funcref_impl.h` provides the specialization body for `std::function_ref`, libstdc++’s C++26 non-owning polymorphic callable wrapper. It sits on top of the lower-level dispatch/storage utilities in `funcwrap.h` and implements the constructor constraints, binding rules, and invocation path for a particular function signature specialization.

## Important APIs/Data Structures
- Partial specializations of `__polyfunc::__skip_first_arg` for member function pointers, used in deduction logic.
- `template<typename _Res, typename... _ArgTypes, bool _Noex> class function_ref<_Res(_ArgTypes...) cv noexcept(_Noex)>`.
- Internal aliases:
  `_Base` (`__polyfunc::_Ref_base`), `_Invoker` (`__polyfunc::_Invoker`), `_ArgsSignature`, and `_TargetQuals`.
- Constructor families:
  function pointer constructor, object-reference constructor, `constant_wrapper` constructor, and `constant_wrapper` plus bound reference/pointer constructors.
- Deleted assignment template that blocks accidental rebinding from unsupported source types.
- `operator()`, which dispatches through `_M_invoke(_M_ptrs, args...)`.

## Control Flow
- Construction selects one of several dispatch strategies entirely at compile time.
- For plain function pointers, `_M_init(__fn)` stores the pointer in the base and `_M_invoke` is set to `_Invoker::_S_ptrs<_Fn*>()`.
- For callable objects, the constructor distinguishes between standard operator wrappers, statically invocable types, convertible `function_ref` sources, and generic referenced objects. That determines whether invocation is direct via non-type template parameter, static member dispatch, reused invoker/base state, or pointer-backed dispatch.
- `constant_wrapper` constructors bind compile-time known callables, with additional static assertions for null function/member pointers and a check guarding constant-expression misuse noted by LWG 4256.
- Runtime call flow is intentionally tiny: after construction, `operator()` simply forwards to the preselected invoker using the stored pointer payload.

## Dependencies
- Requires the scaffolding from `funcwrap.h`, especially `_Ref_base`, `_Invoker`, `constant_wrapper`, callable-trait utilities, and `__polyfunc` helpers.
- Uses standard invocation traits such as `is_invocable_r`, `is_nothrow_invocable_r`, `is_member_pointer_v`, and `remove_reference_t`.
- Included multiple times from `funcwrap.h` under different cv/ref macro definitions to generate the supported specialization set.

## Integration Points
- This file is not standalone; it is textually included by `funcwrap.h` after the common wrapper machinery is defined.
- It completes the public `function_ref` API promised by `<functional>` when `__glibcxx_function_ref` is enabled.
- Deduction guide and interoperability logic allow `function_ref` to bind plain callables, compile-time wrappers, and other compatible `function_ref` instances without heap allocation or ownership transfer.

## Risks
- `function_ref` is non-owning, so lifetime misuse is easy for callers and cannot be prevented by the type system once the constructor accepts a reference.
- The constructor constraints are subtle; incorrect SFINAE or requires-clauses would either reject valid callables or allow ambiguous/dangling bindings.
- Because this file is macro-reincluded for cv-qualified forms, maintenance errors can create qualification-specific inconsistencies that are hard to spot in casual review.
- Null function/member pointer handling mixes compile-time static assertions and runtime assertions, so behavior differs by source form and build mode.

## Test/Build Signals
- Only relevant when `__glibcxx_function_ref` is enabled, i.e. the implementation is targeting the C++26 `function_ref` feature.
- The header comment and inline note cite LWG 4256, highlighting a specific standards defect that this implementation addresses.
- `static_assert` checks for complete parameter types and some constant-expression corner cases provide early compile-time diagnostics rather than runtime failures.
