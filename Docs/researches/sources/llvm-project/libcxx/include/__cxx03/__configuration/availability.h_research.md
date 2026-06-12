# Research: sources/llvm-project/libcxx/include/__cxx03/__configuration/availability.h

## Purpose
`availability.h` defines libc++ availability annotation macros for features whose runtime symbols were introduced in particular LLVM/vendor library versions.

## Important APIs/Data Structures
It defines internal introduction macros and public availability macros such as `_LIBCPP_AVAILABILITY_SYNC`, `_LIBCPP_AVAILABILITY_FILESYSTEM_LIBRARY`, `_LIBCPP_AVAILABILITY_TO_CHARS_FLOATING_POINT`, `_LIBCPP_AVAILABILITY_PMR`, `_LIBCPP_AVAILABILITY_PRINT`, `_LIBCPP_AVAILABILITY_TZDB`, and corresponding `_HAS_*` markers.

## Control Flow
The preprocessor first disables annotations for library builds, unsupported compilers, or explicit opt-out. Otherwise it maps platform/vendor availability levels to attributes and feature-presence macros. Exception/RTTI settings also affect selected availability declarations.

## Dependencies
It depends on compiler and language configuration headers and on vendor/platform macros understood by Clang availability attributes.

## Integration Points
Headers use these macros on declarations that may require newer libc++ dylib symbols, letting compile-time availability diagnostics match runtime library deployment targets.

## Risks
Incorrect annotations either reject valid code or allow code that links/runs against unavailable symbols. Vendor availability annotations must stay synchronized with shipped library versions and feature introduction points.

## Test/Build Signals
Build signals include annotation macros expanding correctly under Clang, GCC, library-build, and opt-out modes. Tests should cover deployment-target diagnostics and absence of annotations where disabled.
