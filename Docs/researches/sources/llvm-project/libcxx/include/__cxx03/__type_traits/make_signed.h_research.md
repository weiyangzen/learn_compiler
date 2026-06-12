# Research: sources/llvm-project/libcxx/include/__cxx03/__type_traits/make_signed.h

## Purpose
Implements the libc++ C++03 `make_signed` type synthesis trait that maps an input type or size property to another type used by numeric or reference metaprogramming. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `__make_signed`, `make_signed`, `_Tp`, `__make_signed_t`, `__signed_types`, `defined`.

Representative declarations include: `template <class _Tp>`; `using __make_signed_t = __make_signed(_Tp);`; `typedef __type_list<signed char,`; `template <class _Tp, bool = is_integral<_Tp>::value || is_enum<_Tp>::value>`; `struct __make_signed{};`.

Local/preprocessor macros include: `_LIBCPP___CXX03___TYPE_TRAITS_MAKE_SIGNED_H`.

Compiler/internal builtin hooks referenced: `__has_builtin`, `__make_signed`, `__make_signed_t`.

## Control Flow
This header participates in compile-time substitution. Instantiation follows alias templates and specializations; there is no runtime branch unless a consuming header materializes the selected type.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__type_traits/copy_cv.h>`, `<__cxx03/__type_traits/is_enum.h>`, `<__cxx03/__type_traits/is_integral.h>`, `<__cxx03/__type_traits/nat.h>`, `<__cxx03/__type_traits/remove_cv.h>`, `<__cxx03/__type_traits/type_list.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Integrated by other libc++ headers through small includes rather than the monolithic `<type_traits>` surface. The names live inside `_LIBCPP_BEGIN_NAMESPACE_STD` and are guarded by `_LIBCPP_*` visibility/configuration macros so public and internal aliases remain ABI-compatible.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; best validated by compile-only/static_assert tests across cv/ref, array, function, and incomplete-type cases.
