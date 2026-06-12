# Research: sources/gcc/libstdc++-v3/include/bits/funcwrap.h

## Purpose
`funcwrap.h` is the common implementation substrate for libstdc++ polymorphic call wrappers: `std::move_only_function`, `std::copyable_function`, and `std::function_ref`. It defines the shared storage model, dispatch machinery, manager operations, deduction support, and the inclusion pattern that pulls in specialization bodies from `mofunc_impl.h`, `cpyfunc_impl.h`, and `funcref_impl.h`.

## Important APIs/Data Structures
- `__polyfunc::_Ptrs`: tagged union for either object pointer storage or function pointer storage.
- `__polyfunc::_Storage`: small-buffer-or-heap storage with `_S_stored_locally`, `_S_nothrow_init`, and `_M_init`.
- `__polyfunc::_Base_invoker` / `_Invoker`: compile-time generated function-pointer dispatch tables for storage-backed and pointer-backed invocation, including `function_ref`-specific static and bound-call helpers.
- `__polyfunc::_Manager`: operation dispatcher for `_Address`, `_Move`, `_Copy`, and `_Destroy`, with strategy selection for function pointers, local objects, heap objects, and trivially copyable local objects.
- `_Mo_base` and `_Cpy_base`: RAII bases implementing move-only and copy-capable ownership semantics over `_Storage`.
- `_Ref_base`: minimal pointer holder used by `function_ref`.
- Public forward declarations and deduction guides for `move_only_function`, `copyable_function`, and `function_ref`.

## Control Flow
- Wrapper construction first chooses a storage strategy: function pointer, locally stored callable, or heap-allocated callable depending on size, alignment, and nothrow-move properties.
- Invocation is indirect but precomputed: each wrapper stores a manager function and/or invoker function pointer selected at compile time from template instantiations of `_Base_invoker`.
- Ownership operations are centralized in `_Manager`; move, copy, address exposure, and destruction all route through one strategy-specific function selected by `_S_select`.
- `_Mo_base::swap`, `_M_move`, `_M_reset`, and `_M_destroy` implement the lifecycle state machine for owning wrappers without exposing storage details to higher-level specializations.
- At the end of the file, repeated textual inclusion under different macro definitions generates the cv/ref-qualified specialization families for move-only and copyable wrappers, and the cv-qualified `function_ref` forms.

## Dependencies
- Includes `<bits/version.h>`, `<bits/invoke.h>`, `<bits/utility.h>`, and for `function_ref`, `<bits/stl_function.h>`.
- Depends heavily on type traits, invocation utilities, and libstdc++ helper aliases like `__like_t`.
- Textually includes `mofunc_impl.h`, `cpyfunc_impl.h`, and `funcref_impl.h` under feature guards.

## Integration Points
- `funcref_impl.h` is layered directly on `_Ref_base` and `_Invoker`.
- `move_only_function` and `copyable_function` specialization bodies reuse `_Mo_base` and `_Cpy_base` rather than reimplementing storage or dispatch.
- `functexcept.h` is indirectly relevant because empty-invocation paths in higher-level wrapper implementations typically throw `bad_function_call`.
- Variant support hooks (`_Never_valueless_alt`) integrate these wrappers with `<variant>` exception-safety guarantees.

## Risks
- This file is extremely macro- and template-heavy; qualification-specific regressions can arise from the repeated-inclusion pattern.
- The small-buffer optimization depends on object size, alignment, and nothrow-move constructibility, so subtle trait mistakes can change object layout or exception guarantees.
- Manager and invoker function pointers are the core type-erasure mechanism; any mismatch between stored object category and selected dispatcher becomes immediate UB.
- `function_ref` support deliberately allows non-owning bindings, while owning wrappers manage destruction; mixing those semantics incorrectly would be dangerous.

## Test/Build Signals
- Entire header is conditional on feature macros for `move_only_function`, `copyable_function`, and `function_ref`, so standard-version and hosted-configuration coverage matter.
- Comments mention defect handling and variant integration, indicating conformance and exception-safety expectations.
- Because wrapper code is mostly inline templates, compile-time coverage across callable categories is as important as runtime tests.
