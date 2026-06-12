# Research: sources/gcc/libsanitizer/ubsan/Makefile.am

## Purpose
Defines the automake source list, flags, and link rules for building `libubsan.la` inside GCC’s imported libsanitizer tree.

## Important APIs/Data Structures
- This file is mostly glue or declarative metadata, so the important surface is the file-level contract rather than a large local API set.

## Control Flow
The file collects the UBSan plugin/runtime sources, chooses common compile flags such as `-fno-exceptions`, `-fno-rtti`, and `-std=gnu++17`, and adds conditional link dependencies on `interception` and `libbacktrace`. It also applies special RTTI-enabled rules only to the C++-ABI-sensitive sources.

## Dependencies
No direct `#include` dependencies are present in the file body; integration is controlled primarily by build selection and symbol naming.

## Integration Points
This is the authoritative hand-maintained build description that `Makefile.in` expands. It ties UBSan to `sanitizer_common`, `interception`, optional `libbacktrace`, and libstdc++ raw C++ flags from the surrounding GCC build system.

## Risks
Source-list drift here can silently omit a runtime translation unit from the library, while incorrect per-file RTTI flags would break vptr and type-hash support. The build flags also encode nontrivial assumptions about exception, RTTI, and visibility behavior across the sanitizer runtime.

## Test/Build Signals
This file is itself the build signal source: if automake regeneration or downstream builds fail, this is one of the first places to inspect. The `libubsan_la_SOURCES` list and RTTI exceptions are the highest-value details.
