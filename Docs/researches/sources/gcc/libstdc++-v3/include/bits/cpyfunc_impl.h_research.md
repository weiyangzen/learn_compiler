# Research: sources/gcc/libstdc++-v3/include/bits/cpyfunc_impl.h

## Purpose
This header provides the specialization body for `std::copyable_function`, the C++26 polymorphic callable wrapper. It implements ownership, construction, invocation, assignment, and swapping for a signature-qualified wrapper while preserving cv/ref/noexcept invocation semantics.

## Important APIs/Data Structures
- `copyable_function<_Res(_ArgTypes...) _GLIBCXX_MOF_CV _GLIBCXX_MOF_REF noexcept(_Noex)>` is the core specialization.
- `_Base = __polyfunc::_Cpy_base` supplies erased storage and common copy/move/reset operations.
- `_Invoker = __polyfunc::_Invoker<_Noex, _Res, _ArgTypes...>` defines the erased call thunk type and factory `_S_storage`.
- `__callable<_Tp>` and `__is_callable_from<_Vt>` constrain admissible targets, including the mirrored cv/ref-qualified callable forms required by the standard wording.
- `_M_invoke` is the per-instance erased function pointer used by `operator()`.
- Friend hooks `__polyfunc::__invoker_of`, `__polyfunc::__base_of`, and `__polyfunc::__is_invoker_convertible` allow interop with other polymorphic function wrappers.

## Control Flow
1. Default and `nullptr_t` construction leave the wrapper empty with `_M_invoke == nullptr`.
2. Copy construction copies the erased base plus the stored invoker thunk; move construction transfers both and nulls the source invoker.
3. Templated target construction first rejects self-wrapping and in-place tags, checks callability, then handles null function/member-pointer cases specially.
4. For ordinary callables, `_M_init` stores the target in erased storage and `_M_invoke` is set to the matching `_Invoker::_S_storage` thunk.
5. For compatible polymorphic-function targets, the constructor either copies or moves the underlying erased base/invoker directly via `__polyfunc::__base_of` and `__polyfunc::__invoker_of`.
6. Assignment uses either direct transfer for move assignment or copy-and-swap/value-construction for copy assignment and generic callable assignment.
7. `operator()` asserts non-emptiness and dispatches through `_M_invoke(this->_M_storage, ...)`, enforcing the signature’s cv/ref/noexcept qualifiers.

## Dependencies
- This file assumes surrounding declarations from the broader polymorphic-function implementation, especially the `__polyfunc` namespace, `_Cpy_base`, `_Invoker`, `_M_init`, `_M_copy`, `_M_move`, `_M_reset`, and `_S_nothrow_init`.
- Uses standard utilities and traits such as `decay_t`, `is_invocable_r`, `is_nothrow_invocable_r`, `is_copy_constructible_v`, `is_constructible_v`, `initializer_list`, `std::exchange`, and `std::forward`.
- Macro parameters `_GLIBCXX_MOF_CV` and `_GLIBCXX_MOF_REF` are supplied by repeated inclusion to generate multiple cv/ref-qualified specializations.

## Integration Points
- Included internally by the `<functional>` implementation to generate the family of `copyable_function` specializations.
- Designed to interoperate with other libstdc++ polymorphic function wrappers via the `__polyfunc` conversion hooks instead of rewrapping when an invoker is already compatible.
- Exposes user-visible semantics through `operator bool`, `operator==(..., nullptr)`, `swap`, and the constrained constructors.

## Risks
- Correctness depends on external erased-storage machinery that is not defined in this file; a mismatch between `_M_invoke` and the stored object layout would be catastrophic.
- The cv/ref/noexcept gating is subtle: small mistakes in `__is_callable_from` could admit or reject targets incorrectly relative to the standard.
- Polymorphic-wrapper interop paths have separate copy and move branches, so source-state handling and self-assignment behavior are easy regression points.
- Because the header is macro-reincluded for qualifier variants, edits must preserve that generation pattern.

## Test/Build Signals
- Build success requires this header to be included in the proper macro context; standalone compilation would not be meaningful.
- Functional signals come from `copyable_function` tests covering empty wrappers, null targets, callable qualification matching, copy/move assignment, in-place construction, and interoperability with other polymorphic wrappers.
- The `static_assert` checks for complete parameter types and copy-constructible targets provide early compile-time validation.
