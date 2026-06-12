# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/add_pointer.h

## Purpose
Implements the libc++ C++03 `add_pointer` type transformation trait that adds a qualifier or reference/pointer form while preserving invalid-reference SFINAE rules from the standard type trait contract. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `__add_pointer_impl`, `add_pointer`, `_Tp`, `__add_pointer_t`, `defined`.

Representative declarations include: `template <class _Tp>`; `using __add_pointer_t = __add_pointer(_Tp);`; `template <class _Tp, bool = __libcpp_is_referenceable<_Tp>::value || is_void<_Tp>::value>`; `struct __add_pointer_impl {`; `typedef _LIBCPP_NODEBUG __libcpp_remove_reference_t<_Tp>* type;`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_ADD_POINTER_H`.

Compiler/internal builtin hooks referenced: `__has_builtin`.

## Control Flow
This header participates in compile-time substitution. Instantiation follows alias templates and specializations; there is no runtime branch unless a consuming header materializes the selected type.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/is_referenceable.h>`, `<__cxx03/__type_traits/is_void.h>`, `<__cxx03/__type_traits/remove_reference.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
