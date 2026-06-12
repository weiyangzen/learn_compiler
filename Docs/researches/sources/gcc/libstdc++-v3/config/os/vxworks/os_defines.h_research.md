# Research: sources/gcc/libstdc++-v3/config/os/vxworks/os_defines.h

## Purpose
This file is the central VxWorks-specific preprocessor adaptation layer for libstdc++. It encodes version-aware policy about weak references, TLS, C99 math integration, interaction with DinkumWare-era headers, namespace-safe min/max handling, and suppression of VxWorks inline definitions.

## Important APIs / Data Structures
- `_GLIBCXX_USE_WEAK_REF` is enabled only for VxWorks 7 RTP builds.
- `_GLIBCXX_HAVE_TLS` is enabled for VxWorks 6.6 and newer.
- For VxWorks 7, `_GLIBCXX_USE_C99_MATH` is forced on, `_GLIBCXX_USE_C99_FP_MACROS_DYNAMIC` is forced off, and `_HAS_TR1_DECLARATIONS` is forced to `0`.
- For pre-7 RTPs, `_GLIBCXX_INCLUDE_NEXT_C_HEADERS`, `_GLIBCXX_USE_C99_FP_MACROS_DYNAMIC`, and `__CORRECT_ISO_CPP11_MATH_H_PROTO_FP` are defined.
- `NOMINMAX` is forced to `1`, and `_NO_CPP_INLINES` is forced to `1`.

## Control Flow
- There is no runtime logic, but there is extensive compile-time branching on VxWorks version and `__RTP__`.
- The file first includes `<_vxworks-versions.h>` to classify the environment, then applies branch-specific macro policy.
- In pre-7 kernel builds it includes `<vxWorks.h>` directly because libstdc++ expects that header environment to be active.

## Dependencies
- Depends on `<_vxworks-versions.h>` and, for some branches, `<vxWorks.h>`.
- Depends on VxWorks and DinkumWare headers honoring the feature macros and suppression switches defined here.
- Included before the rest of libstdc++ headers, so the effects are library-wide.

## Integration Points
- Shapes how system C and C++ headers are seen by libstdc++ across the entire VxWorks target.
- Coordinates libstdc++ configuration with the surrounding vendor runtime, especially on VxWorks 7 where DinkumWare assumptions exist in system headers.
- Prevents VxWorks-supplied inline definitions and min/max macros from colliding with libstdc++ implementations.

## Risks
- The file has a large blast radius: a wrong macro here can change header contents, ABI expectations, math behavior, or feature availability across the library.
- Version-conditional policy is easy to let drift as VxWorks evolves.
- Disabling TR1 declarations and system inlines is necessary for integration, but it tightly couples libstdc++ to vendor header behavior.

## Test / Build Signals
- Build-time signal is the ability to compile libstdc++ against multiple VxWorks version and mode combinations without header conflicts.
- Runtime signal is indirect and broad: math functionality, TLS behavior, weak reference use, and standard header interoperability all depend on this file.
- Cross-version CI is especially important here because most branches are compile-time-only and cannot be validated from a single target build.
