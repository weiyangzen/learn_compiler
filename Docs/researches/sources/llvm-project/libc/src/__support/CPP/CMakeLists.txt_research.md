# Research: sources/llvm-project/libc/src/__support/CPP/CMakeLists.txt

## Purpose
Declares freestanding C++ support library targets that mimic a small subset of the C++ standard library for libc internals.

## Important APIs/Data Structures
Adds header libraries for `algorithm`, `array`, `bit`, `bitset`, `cstddef`, `functional`, `limits`, `mutex`, `span`, `string_view`, `string`, `stringstream`, `optional`, `type_traits`, `utility`, `atomic`, `expected`, `scope`, `tuple`, `simd`, and an object library for `new`.

## Control Flow
CMake defines each target with headers and dependencies. The `type_traits` aggregate includes many individual trait headers; `new` compiles `new.cpp` in addition to publishing `new.h`.

## Dependencies
Depends on LLVM libc CMake helpers, proxy header targets, macro targets, memory utility targets, and number/string support targets.

## Integration Points
Provides build target names consumed by support libraries and libc implementations, allowing standard-library-like functionality without depending on hosted C++ library components.

## Risks
Missing a header from the aggregate target or dependency list can break modular builds. Adding non-freestanding dependencies would undermine device and bootstrap use cases.

## Test/Build Signals
Build signal is successful generation of the `libc.src.__support.CPP.*` targets and compilation of `libc.src.__support.CPP.new`.
