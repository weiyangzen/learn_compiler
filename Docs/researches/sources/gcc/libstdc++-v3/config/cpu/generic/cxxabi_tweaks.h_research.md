# Research: sources/gcc/libstdc++-v3/config/cpu/generic/cxxabi_tweaks.h

## Purpose
Defines the baseline ABI tweaks used by libsupc++ on targets that follow the generic guard-variable and constructor-helper conventions.

## Important APIs/Data Structures
Provides generic `_GLIBCXX_GUARD_*` macros, a 64-bit `__guard` typedef via `mode(__DI__)`, and the generic void-return typedefs/macros for `__cxa_vec_ctor_return_type` and `__cxa_cdtor_return_type`.

## Control Flow
This header is compile-time-only. It establishes the generic ABI contract for guard bits in the first byte of a 64-bit guard variable and leaves execution to ABI runtime code that consumes the macros.

## Dependencies
Consumed by C++ ABI runtime headers and code-generation expectations around local static initialization and array construction.

## Integration Points
Used when no target-specific `cxxabi_tweaks.h` overrides the generic behavior. It anchors the default libstdc++/libsupc++ ABI for guard variables.

## Risks
ABI mismatches here are severe: generated code and runtime support must agree exactly on guard layout and helper return types. Because the file is all macros/typedefs, errors propagate widely but can be hard to localize.

## Test/Build Signals
Build signal: default choice on generic targets. Test signal: local-static thread-safety tests and ABI compatibility checks are the important downstream validators.
