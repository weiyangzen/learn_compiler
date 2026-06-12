# Research: sources/gcc/libstdc++-v3/include/bits/invoke.h

## Purpose
This header implements libstdc++’s internal `INVOKE` core: the machinery behind `std::invoke`, `std::invoke_r`, and many higher-level facilities such as `std::function`, `std::bind`, and concept-based invocability traits.

## Important APIs/data structures
- `__invfwd` forwards objects like `std::reference_wrapper` as lvalue references instead of blindly applying `std::forward`.
- `__invoke_impl` has overloads for:
  - ordinary callable invocation,
  - member function invocation through object reference,
  - member function invocation through pointer-like dereference,
  - member object access through object reference,
  - member object access through pointer-like dereference.
- `__invoke` computes `__invoke_result`, selects an invocation tag, and dispatches to the matching `__invoke_impl`.
- `__invoke_r` adds requested result-type conversion and splits into a C++17 SFINAE-friendly form and a C++11/14 compatibility form.

## Control flow
- Call sites enter through `__invoke` or `__invoke_r`.
- `__invoke_result<_Callable, _Args...>` determines both the return type and the internal dispatch tag (`__invoke_other`, `__invoke_memfun_ref`, and so on).
- `__invoke` forwards to `__invoke_impl<__type>(__tag{}, ...)`, which picks the correct semantic path for free functions, function objects, pointers to members, or dereferenced smart-pointer-like operands.
- In C++17+, `__invoke_r` first checks `is_invocable_r_v` and then either discards the result for `void` or returns the converted result.
- In C++11/14 mode, `__invoke_r` is intentionally less constrained and includes a dangling-reference static assertion when the compiler provides `__reference_converts_from_temporary`.

## Dependencies
- `<type_traits>` supplies `enable_if_t`, `is_invocable_r_v`, `remove_reference`, and the internal invoke-result traits used here.
- `<bits/move.h>` provides `std::forward`.
- The file depends on internal libstdc++ invoke tags and traits such as `__invoke_result`, `__inv_unwrap`, and `__is_nothrow_invocable`.

## Integration points
- This header is a foundational building block for callable support throughout libstdc++.
- Iterator/ranges concepts in other headers consume `invoke_result_t` and invocability traits whose behavior is rooted in this dispatch logic.
- Facilities that need uniform callable semantics across function pointers, member pointers, lambdas, and wrappers all integrate through `__invoke` rather than duplicating dispatch rules.

## Risks
- Member-pointer dispatch is notoriously subtle; regressions here can affect a wide span of library features indirectly.
- The C++11/14 `__invoke_r` path is explicitly non-SFINAE-friendly, so misuse can produce harder errors than newer language modes.
- Reference-wrapper unwrapping is centralized in `__invfwd`; breaking that contract would silently alter invocation categories.
- The file relies on internal trait correctness for noexcept and return-type deduction, so trait drift elsewhere would surface here.

## Test/build signals
- Successful compilation of higher-level callable facilities is a broad build signal because they instantiate this machinery heavily.
- Runtime/conformance tests should cover all invocation forms: ordinary callables, member functions, member objects, reference wrappers, smart-pointer-like operands, `void` and non-`void` `invoke_r`, and dangling-reference rejection.
- The explicit split between pre-C++17 and C++17+ behavior means the testsuite needs language-mode coverage, not just one standard level.
