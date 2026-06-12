# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/invoke.h

## Purpose
Implements libc++ C++03 `std::__invoke` and invocability detection across member function pointers, member object pointers, reference wrappers, pointer-like objects, and ordinary callables. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `__member_pointer_class_type`, `__invokable_r`, `__nothrow_invokable_r_imp`, `__invoke_of`, `__invoke_void_return_wrapper`, `_DecayedFp`, `_Ret`, `_ClassType`, `_Fp`, `_A0`, `_DecayFp`, `_DecayA0`, `_ClassT`, `_XFp`, `_Tp`, `__enable_if_bullet1`, `__enable_if_bullet2`, `__enable_if_bullet3`, `__enable_if_bullet4`, `__enable_if_bullet5`, `__enable_if_bullet6`, `_Result`, `__invokable`, `__nothrow_invokable_r`.

Representative declarations include: `template <class _DecayedFp>`; `struct __member_pointer_class_type {};`; `template <class _Ret, class _ClassType>`; `struct __member_pointer_class_type<_Ret _ClassType::*> {`; `typedef _ClassType type;`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_INVOKE_H`.

Compiler/internal builtin hooks referenced: `__is_core_convertible`, `__is_reference_wrapper`.

## Control Flow
Overload resolution selects one of the seven `INVOKE` cases: member function on object/base, reference_wrapper, pointer-like object, member object on the same three receiver forms, or ordinary callable. Detection aliases call these overloads in unevaluated contexts and fall back to `__nat` on substitution failure.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/conditional.h>`, `<__cxx03/__type_traits/decay.h>`, `<__cxx03/__type_traits/enable_if.h>`, `<__cxx03/__type_traits/integral_constant.h>`, `<__cxx03/__type_traits/is_base_of.h>`, `<__cxx03/__type_traits/is_core_convertible.h>`, `<__cxx03/__type_traits/is_member_pointer.h>`, `<__cxx03/__type_traits/is_reference_wrapper.h>`, `<__cxx03/__type_traits/is_same.h>`, `<__cxx03/__type_traits/is_void.h>`, `<__cxx03/__type_traits/nat.h>`, `<__cxx03/__utility/declval.h>`, `<__cxx03/__utility/forward.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix; SFINAE conditions must stay narrow so overload sets remain compatible with standard wording; reference-wrapper handling must preserve reference semantics instead of accidentally copying objects.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; noexcept annotations are part of build verification; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
