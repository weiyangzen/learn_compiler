# Research: sources/llvm-project/compiler-rt/lib/tsan/dd/CMakeLists.txt

## Purpose
Configures the experimental deadlock detector runtime build.

## Important APIs/Data Structures
Defines `DD_CFLAGS`, `DD_SOURCES`, `DD_LINKLIBS`, object library `RTDD`, and runtimes `clang_rt.dd` and `clang_rt.dyndd`.

## Control Flow
The script disables RTTI, collects sanitizer/interception objects, and only emits static and shared DD runtimes for 64-bit Linux-like x86_64 targets excluding Apple and Android.

## Dependencies
Depends on compiler-rt CMake helpers, sanitizer common/interception objects, unwinder/C++ ABI libs, and optional dl/rt/pthread libs.

## Integration Points
Adds the `dd` metatarget and makes `compiler-rt` depend on it; runtime sources are `dd_rtl.cpp` and `dd_interceptors.cpp`.

## Risks
The support matrix is intentionally narrow. Shared and static variants use different object composition and link requirements.

## Test/Build Signals
Build signal is target creation for `clang_rt.dd`, `RTDD`, and `clang_rt.dyndd` on supported hosts.
