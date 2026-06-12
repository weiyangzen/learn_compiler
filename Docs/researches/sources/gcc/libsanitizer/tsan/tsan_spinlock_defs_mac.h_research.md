# Research: sources/gcc/libsanitizer/tsan/tsan_spinlock_defs_mac.h

## Purpose
Supplies Darwin-only forward declarations for deprecated `OSSpinLock` APIs so the macOS interceptor file can still compile against SDKs that removed those declarations.

## Important APIs/Data Structures
- Key macros/constants: `TSAN_SPINLOCK_DEFS_MAC_H`.

## Control Flow
There is no runtime control flow here; the header only exposes the typedef and three function declarations under `SANITIZER_APPLE`.

## Dependencies
Visible source dependencies: `<stdint.h>`. Important compile/runtime gates: `SANITIZER_APPLE`, `TSAN_SPINLOCK_DEFS_MAC_H`.

## Integration Points
Its only meaningful integration point is `tsan_interceptors_mac.cpp`, which references these symbols when building ThreadSanitizer for Apple targets. The header exists to preserve source compatibility across SDK revisions while the symbols still exist in the system libraries.

## Risks
The risk is drift between these declarations and the real ABI in the operating system. Because the APIs are deprecated and header-removed, mistakes will compile but fail later at link or runtime.

## Test/Build Signals
The build signal is simple: Apple-target TSan builds keep compiling even when current SDK headers omit `OSSpinLock`. Runtime coverage comes indirectly from macOS interceptor tests that still touch legacy spinlock paths.
