# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/decay.h

## Purpose
implements standard decay rules used when storing forwarding arguments by value and when normalizing callable/tuple inputs The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `decay`, `__decay`, `_LIBCPP_TEMPLATE_VIS`, `_Tp`, `_Up`, `__decay_t`, `defined`.

Representative declarations include: `template <class _Tp>`; `using __decay_t _LIBCPP_NODEBUG = __decay(_Tp);`; `template <class _Tp>`; `struct decay {`; `using type _LIBCPP_NODEBUG = __decay_t<_Tp>;`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_DECAY_H`.

Compiler/internal builtin hooks referenced: `__has_builtin`.

## Control Flow
This header participates in compile-time substitution. Instantiation follows alias templates and specializations; there is no runtime branch unless a consuming header materializes the selected type.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/add_pointer.h>`, `<__cxx03/__type_traits/conditional.h>`, `<__cxx03/__type_traits/is_array.h>`, `<__cxx03/__type_traits/is_function.h>`, `<__cxx03/__type_traits/is_referenceable.h>`, `<__cxx03/__type_traits/remove_cv.h>`, `<__cxx03/__type_traits/remove_extent.h>`, `<__cxx03/__type_traits/remove_reference.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
