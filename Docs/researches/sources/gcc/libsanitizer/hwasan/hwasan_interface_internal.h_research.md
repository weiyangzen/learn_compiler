# Research: sources/gcc/libsanitizer/hwasan/hwasan_interface_internal.h

## Purpose
This header declares the internal C ABI exported by `libhwasan` to compiler-generated instrumentation, platform startup code, and a few runtime collaborators.

## Important APIs/Data Structures
It declares initialization hooks (`__hwasan_init`, `__hwasan_init_static`), DSO hooks (`__hwasan_library_loaded`, `__hwasan_library_unloaded`), the dynamic shadow address symbol, all public load/store entry points, tagging helpers, longjmp/vfork hooks, allocator-tagging toggles, memory intrinsic wrappers, thread enter/exit hooks, and fiber no-op hooks. It also re-exports key integer typedefs from `__sanitizer`.

## Control Flow
The header itself has no executable flow. Its function declarations define the stable interface expected by compiler instrumentation and by platform/startup code. The comments around stack-history and fiber APIs document intended producer-consumer relationships with the compiler frontend.

## Dependencies
It depends on `sanitizer_internal_defs.h`, POSIX platform-limit definitions, and `<link.h>`.

## Integration Points
This is the main ABI contract tying together `hwasan.cpp`, `hwasan_memintrinsics.cpp`, platform files, compiler-emitted checks, and runtime startup objects like `hwasan_preinit.cpp`.

## Risks
Changes here are high-impact because the compiler and runtime must agree exactly on symbol names and signatures. The header mixes exported hooks from several subsystems, so even small interface drift can break startup, instrumentation, or sanitizer builtins.

## Test/Build Signals
Link-time resolution of the declared symbols is the main signal. The volume of declared entry points also makes this header a useful checklist for runtime ABI completeness.
