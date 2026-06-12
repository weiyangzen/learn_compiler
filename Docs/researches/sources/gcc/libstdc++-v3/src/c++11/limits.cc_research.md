# Research: sources/gcc/libstdc++-v3/src/c++11/limits.cc

## Purpose
This file provides out-of-line definitions for the static data members of `numeric_limits` specializations in pre-inline-variable modes. It exists specifically for C++11/C++14 library builds.

## Important APIs/Data Structures
It defines the full set of static members for `__numeric_limits_base` and for many `numeric_limits<T>` specializations, such as `is_specialized`, `digits`, `is_signed`, `has_infinity`, `round_style`, and related traits. The file uses `#define const _GLIBCXX_USE_CONSTEXPR` so these definitions match the library’s constexpr configuration.

## Control Flow
There is no runtime control flow. The file is a long sequence of out-of-line constant definitions grouped by type.

## Dependencies
It includes `<limits>` and requires that `__cpp_inline_variables` not be enabled, otherwise it hard-errors. Optional branches depend on `_GLIBCXX_USE_WCHAR_T` and other type-support configuration macros inside the header-provided specializations.

## Integration Points
Any code that odr-uses `numeric_limits<T>` static members in C++11/C++14 depends on these definitions. The file is part of the ABI surface for primitive type traits.

## Risks
The risk is mostly omission: forgetting a static member or a supported type causes unresolved symbols only in certain compilation modes. Because the file mirrors header declarations manually, it must stay synchronized with the set of supported `numeric_limits` specializations.

## Test/Build Signals
The main signal is successful linkage of code that odr-uses `numeric_limits` static members under C++11/C++14. A build in C++17 mode should reject this file because inline variables make it unnecessary.
