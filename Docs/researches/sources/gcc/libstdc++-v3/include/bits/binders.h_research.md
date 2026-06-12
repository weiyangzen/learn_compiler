# Research: sources/gcc/libstdc++-v3/include/bits/binders.h

## Purpose
This header implements the internal binder machinery used for C++20-era call wrappers that bind arguments to the front or back of an invocation sequence. It provides a compact, forwarding-correct representation of bound arguments and an `operator()` surface that preserves value category and `noexcept` behavior.

## Important APIs/data structures
- `_Indexed_bound_arg<size_t, _Tp>`: wraps one stored bound argument and tags it with an index so multiple bound arguments can be inherited without ambiguity.
- `_Bound_arg_storage<_IndexedArgs...>`: variadic base-class aggregate that stores all bound arguments and applies them in order via `_S_apply`.
- `__make_bound_args<_BoundArgs...>(_Args&&...)`: constructs either a single stored bound argument directly or a `_Bound_arg_storage` instance for multiple arguments.
- `template<bool _Back, typename _Fd, typename... _BoundArgs> class _Binder`:
  - `_Result_t<_Self, _CallArgs...>` computes the invocation result type with bound arguments inserted at the front or back.
  - `_S_noexcept_invocable<_Self, _CallArgs...>()` computes the matching `noexcept` condition.
  - constructor `_Binder(int, _Fn&&, _Args&&...)` stores the callable and bound arguments.
  - `operator()` overload set supports `&`, `const&`, `&&`, and `const&&` receivers, or a single deducing-`this` form when `_GLIBCXX_EXPLICIT_THIS_PARAMETER` is enabled.
  - `_S_call` performs the actual `std::__invoke`.
- Aliases:
  - `_Bind_front_t`
  - `_Bind_back_t`

## Control flow
- The header is only active when `__cplusplus >= 202002L`.
- Construction flow:
  - `_Binder` statically requires the stored callable and all stored bound argument types to be move-constructible.
  - The constructor forwards the callable into `_M_fd` and normalizes the bound arguments via `__make_bound_args`.
  - `__make_bound_args` chooses a special single-argument representation to avoid the aggregate wrapper when only one bound argument exists.
- Call flow:
  - `operator()` resolves to `_S_call`, preserving the cvref-qualification of both the binder object and its members using `__like_t`.
  - `_S_call` dispatches by bound-argument count:
    - more than one bound argument: use `_BoundArgsStorage::_S_apply`,
    - zero bound arguments: invoke the callable with only the call-site arguments,
    - one bound argument: directly invoke with that single stored value inserted before or after call-site arguments depending on `_Back`.
  - `_Bound_arg_storage::_S_apply` expands the stored `_M_val` members in index order and invokes the callable in either front-bound or back-bound order.
- Exception specification and viability are computed from the same argument ordering rules used for invocation, so the selected overload’s type system mirrors runtime behavior.

## Dependencies
- Direct includes:
  - `<bits/invoke.h>`
  - `<bits/move.h>`
- The implementation also depends on standard utility machinery that is visible by name in the file:
  - `std::__invoke`
  - `invoke_result`
  - `is_nothrow_invocable_v`
  - `decay_t`
  - `index_sequence` / `index_sequence_for`
  - `std::forward`, `std::move`, `std::declval`
  - `__like_t` for cvref propagation

## Integration points
- This header is an internal implementation detail for `<functional>`.
- `_Bind_front_t` and `_Bind_back_t` are the reusable internal result types that higher-level APIs can instantiate for `bind_front`/`bind_back` style facilities.
- The design aligns with newer callable wrappers by preserving receiver qualifiers and forwarding categories, which is important when stored callables are move-only or have ref-qualified call operators.

## Risks
- The header comment references `move_only_function`, `copyable_function`, and `function_ref`, but the actual contents implement binder support. That mismatch can mislead maintenance work if a reader trusts the banner more than the body.
- Behavior is sensitive to cvref propagation through `__like_t`; mistakes here would cause subtle overload-resolution or lifetime bugs rather than obvious compile failures.
- The single-bound-argument special case changes storage representation relative to the multi-argument case. That optimization is intentional, but it means downstream code must not assume `_M_bound_args` is always an aggregate wrapper.
- There are dual `operator()` strategies controlled by `_GLIBCXX_EXPLICIT_THIS_PARAMETER`. Divergence between those branches could create compiler- or mode-specific behavior differences.

## Test/build signals
- The entire header is gated on C++20.
- `static_assert(is_move_constructible_v<_Fd>)` and the fold-expression check on `_BoundArgs` are immediate compile-time validation signals.
- `requires true` on the non-deducing-`this` overloads forces them into the constrained-overload model even though the constraint is trivial; this is a signal that overload participation and deleted fallback overloads are intentional.
- The pervasive `constexpr` and computed `noexcept` specifications indicate these wrappers are expected to work in constant-evaluation-friendly and exception-precise contexts.
