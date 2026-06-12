# Research: sources/gcc/libstdc++-v3/include/bits/mofunc_impl.h

## Purpose
`bits/mofunc_impl.h` supplies the specialization body for `std::move_only_function`. It is a macro-parameterized implementation fragment that gets included multiple times to generate the cv/ref/noexcept variants required by the C++23 callable wrapper.

## Important APIs/Data Structures
- Partial specialization of `move_only_function<_Res(_ArgTypes...) cv ref noexcept(_Noex)>`.
- Inheritance from `__polyfunc::_Mo_base`, which owns storage and move/reset behavior.
- `_Invoker` alias for the generated call trampoline type.
- Stored invoker pointer `_M_invoke`.
- Constraints such as `__is_callable_from<_Vt>` and null-target detection for function pointers, member pointers, and compatible polymorphic wrappers.

## Control Flow
- Macros `_GLIBCXX_MOF_CV`, `_GLIBCXX_MOF_REF`, and related helpers determine which function-qualification variant is being emitted.
- Constructors either produce an empty wrapper, move from another wrapper, or initialize storage for a new callable target.
- Converting construction has a special path for compatible polymorphic function wrappers: it may materialize a temporary, move the base storage, and steal the invoker.
- `operator bool` checks whether `_M_invoke` is non-null.
- `operator()` asserts non-emptiness and dispatches through `_M_invoke` using the stored erased state plus forwarded arguments.
- Assignment from a new callable is implemented by constructing a temporary and `swap`ping.

## Dependencies
- Requires surrounding declarations from the `functional` implementation, especially `move_only_function`, `__polyfunc::_Mo_base`, `_Invoker`, storage helpers, and trait utilities.
- Depends on utilities such as `std::__exchange`, `std::forward`, and type traits/concepts from other headers.
- Assumes C++23 support for `move_only_function` and constrained templates.

## Integration Points
- Included by the higher-level `<functional>` implementation to instantiate all qualified `move_only_function` forms.
- Bridges user-visible callable wrapper semantics with the internal type-erasure/storage framework in `__polyfunc`.
- The compatibility path for other polymorphic wrappers makes it part of the larger callable-wrapper interoperability story in libstdc++.

## Risks
- This header is include-fragment code, not a standalone header; misuse outside its expected macro context would fail badly.
- Cv/ref/noexcept qualification correctness is the central semantic risk and is easy to regress with macro or trait changes.
- Type-erasure move and conversion paths must keep storage ownership and invoker pointers synchronized or wrappers become empty/dangling incorrectly.

## Test/Build Signals
- Important tests cover empty-state behavior, move-only target storage, qualified invocation (`const`, lvalue/rvalue ref, noexcept), self-assignment handling, and conversion from compatible wrappers.
- Build failures often show up as concept-constraint mismatches or missing scaffolding from the surrounding `functional` implementation.
- Because the implementation is reused across variants, one defect here can break every `move_only_function` qualification form.
