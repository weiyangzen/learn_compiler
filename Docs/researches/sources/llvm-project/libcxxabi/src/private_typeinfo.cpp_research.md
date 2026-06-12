# Research: sources/llvm-project/libcxxabi/src/private_typeinfo.cpp

## Purpose
`private_typeinfo.cpp` implements libc++abi's private Itanium ABI RTTI behavior for exception handler matching and `dynamic_cast`. It supplies virtual destructors for the private type-info classes declared in `private_typeinfo.h`, implements `can_catch` for fundamental, class, pointer, and pointer-to-member types, and exports the compiler-facing `extern "C"` `__dynamic_cast` entry point.

## Important APIs/Data Structures
The main exported API is `__dynamic_cast(const void *static_ptr, const __class_type_info *static_type, const __class_type_info *dst_type, std::ptrdiff_t src2dst_offset)`, which returns an adjusted destination pointer or null. Internal helpers include `dyn_cast_get_derived_info`, `dyn_cast_to_derived`, `dyn_cast_try_downcast`, and `dyn_cast_slow`.

`derived_object_info` carries the complete object pointer, dynamic type, and offset from the static subobject to the complete object. `__dynamic_cast_info` is the shared search accumulator: it records destination candidates, path visibility, candidate counts, early-stop flags, object availability, and virtual-base ambiguity state.

The implemented class methods are the behavioral core of `__shim_type_info`, `__fundamental_type_info`, `__array_type_info`, `__function_type_info`, `__enum_type_info`, `__class_type_info`, `__si_class_type_info`, `__vmi_class_type_info`, `__pbase_type_info`, `__pointer_type_info`, and `__pointer_to_member_type_info`. `is_equal` centralizes RTTI equality and optionally falls back to `strcmp` for incomplete or forgiving cases.

## Control Flow
`__dynamic_cast` first recovers the complete dynamic object by reading vtable metadata from `static_ptr`; the implementation has separate handling for relative vtables and pointer-authenticated vtable pointers. If the dynamic type already equals the destination type, `dyn_cast_to_derived` checks that the static subobject is reached by a public path and returns the complete object pointer. Otherwise, `dyn_cast_try_downcast` uses a nonnegative `src2dst_offset` hint to attempt a fast downcast candidate before `dyn_cast_slow` performs the full graph search.

The slow search traverses the RTTI inheritance DAG using `search_below_dst` and `search_above_dst`. Class nodes record whether the source static subobject is above or below destination candidates, whether paths are public, and whether a candidate is ambiguous. `__base_class_type_info` adjusts the current pointer by stored base offsets, reading virtual base offsets through the vtable when necessary.

Exception matching flows through virtual `can_catch` methods. Fundamental and enum handlers compare RTTI directly; array and function references never catch converted thrown values; class handlers accept exact matches or unambiguous public bases; pointer handlers implement null pointer, qualification, `void*`, nested pointer, and class-base conversions; pointer-to-member handlers implement exact/qualification matching and special `nullptr_t` null representations.

## Dependencies
The file directly includes `private_typeinfo.h`, `abort_message.h`, `<cassert>`, `<cstddef>`, `<cstdint>`, and `<string.h>`. Optional compile-time dependencies are `<sys/syslog.h>` and `<atomic>` for `_LIBCXXABI_FORGIVING_DYNAMIC_CAST`, and `<ptrauth.h>` for `__has_feature(ptrauth_calls)`.

It depends on ABI layout conventions for vtables, base-class offset flags, relative vtable components, and `std::type_info` comparison semantics. It also depends on type IDs such as `typeid(std::nullptr_t)` and `typeid(void)` for special catch conversions.

## Integration Points
The file is coupled to `private_typeinfo.h` for RTTI class layouts and to compiler code generation through the ABI symbol `__dynamic_cast`. Exception handling code calls `__shim_type_info::can_catch` implementations to decide whether a catch handler matches and how to adjust the caught pointer.

The implementation integrates with platform configuration through `_LIBCXXABI_FORGIVING_DYNAMIC_CAST`, `__has_feature(cxx_abi_relative_vtable)`, and pointer authentication support. It also relies on libc++abi visibility macros and assertions supplied by the local configuration headers.

## Risks
The code reads ABI metadata directly from object vtables; incorrect assumptions about relative vtables, pointer authentication stripping, base offsets, or virtual base offsets can produce invalid pointer adjustment. The dynamic-cast search is subtle because public/private paths, repeated bases, diamonds, and ambiguous candidates are all encoded in shared mutable state.

RTTI equality is a portability risk. The default path uses `std::type_info` comparison, while the optional forgiving path compares names only after detected inconsistencies; hidden type-info visibility or duplicate type_info objects can affect dynamic casts and exception catches. Pointer and pointer-to-member catch matching is also sensitive to qualification masks, noexcept/function-pointer rules, and null pointer representation.

## Test/Build Signals
Relevant build signals include successful compilation under normal, no-exceptions, relative-vtable, pointer-authentication, and forgiving-dynamic-cast configurations. Runtime signals should include passing dynamic-cast tests for single inheritance, multiple inheritance, virtual bases, diamonds, private bases, ambiguous bases, and downcast hints.

Exception tests should cover class base catches, pointer catches, `nullptr_t` catches, nested pointer qualification conversions, pointer-to-member catches, incomplete-type string comparison paths, and the no-object path for thrown null pointers. ABI tests are especially important because most failures appear as wrong pointer adjustment, failed handler matching, or null results from valid casts.
