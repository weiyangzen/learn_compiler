# Research: sources/llvm-project/libcxx/include/__cxx03/math.h

## Purpose
C compatibility forwarding header for `<math.h>` in the libc++ C++03 include tree. It coordinates platform math declarations with libc++ overload headers, classification helpers, and arithmetic SFINAE used by C++ callers. The header is part of the `__cxx03` libc++ compatibility implementation and should be read as a low-level building block rather than an isolated public facility.

## Important APIs/Data Structures
Primary declared names observed in the header: `_A1`, `std`, `abs`, `acos`, `acosf`, `acosl`, `asin`, `asinf`, `asinl`, `atan`, `atanf`, `atanl`, `atan2`, `atan2f`, `atan2l`, `ceil`, `ceilf`, `ceill`, `cos`, `cosf`, `cosl`, `cosh`, `coshf`, `coshl`.

Representative declarations include: `template <class = int>`; `_LIBCPP_NODISCARD inline _LIBCPP_HIDE_FROM_ABI int fpclassify(float __x) _NOEXCEPT {`; `template <class = int>`; `_LIBCPP_NODISCARD inline _LIBCPP_HIDE_FROM_ABI int fpclassify(double __x) _NOEXCEPT {`; `template <class = int>`.

Local/preprocessor macros include: `_LIBCPP___CXX03_MATH_H`.

Compiler/internal builtin hooks referenced: `__builtin_fpclassify`, `__has_include_next`.

## Control Flow
Control flow is preprocessor-driven: include-next/system header selection, macro push/pop hygiene, and conditional declarations depend on libc++ configuration macros and C library availability.

## Dependencies
`<__cxx03/__config>`, `<__cxx03/__math/abs.h>`, `<__cxx03/__math/copysign.h>`, `<__cxx03/__math/error_functions.h>`, `<__cxx03/__math/exponential_functions.h>`, `<__cxx03/__math/fdim.h>`, `<__cxx03/__math/fma.h>`, `<__cxx03/__math/gamma.h>`, `<__cxx03/__math/hyperbolic_functions.h>`, `<__cxx03/__math/hypot.h>`, `<__cxx03/__math/inverse_hyperbolic_functions.h>`, `<__cxx03/__math/inverse_trigonometric_functions.h>`, `<__cxx03/__math/logarithms.h>`, `<__cxx03/__math/min_max.h>`, `<__cxx03/__math/modulo.h>`, `<__cxx03/__math/remainder.h>`, `<__cxx03/__math/roots.h>`, `<__cxx03/__math/rounding_functions.h>`, `<__cxx03/__math/traits.h>`, `<__cxx03/__math/trigonometric_functions.h>`, `<__cxx03/__type_traits/enable_if.h>`, `<__cxx03/__type_traits/is_floating_point.h>`, `<__cxx03/__type_traits/is_integral.h>`, `<__cxx03/stdlib.h>` Configuration/ABI hooks used here include `_LIBCPP_HAS_NO_PRAGMA_SYSTEM_HEADER`, `_LIBCPP_BEGIN_NAMESPACE_STD`.

## Integration Points
Sits at the boundary between libc++ C++ headers and the platform C library. Include order, macro cleanup, and module annotations determine how it composes with both C and C++ translation units.

## Risks
compiler builtin availability and spelling must match the supported Clang/GCC/MSVC matrix; SFINAE conditions must stay narrow so overload sets remain compatible with standard wording; C library macro/function differences can affect overload visibility and classification behavior.

## Test/Build Signals
include guard present; declarations are inside the libc++ std namespace macro; noexcept annotations are part of build verification; best validated by header self-containment and platform C compatibility tests.
