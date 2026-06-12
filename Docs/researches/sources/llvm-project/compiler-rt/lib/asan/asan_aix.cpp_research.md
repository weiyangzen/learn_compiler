# Research: sources/llvm-project/compiler-rt/lib/asan/asan_aix.cpp

## Purpose

`asan_aix.cpp` provides AIX-specific ASan platform hooks, mostly as no-op implementations where AIX does not need the generic platform behavior.

## Important APIs/Data Structures

The file defines `TryReExecWithoutASLR()`, `AsanCheckIncompatibleRT()`, `AsanCheckDynamicRTPrereqs()`, `InitializePlatformExceptionHandlers()`, `AsanDoesNotSupportStaticLinkage()`, `InitializePlatformInterceptors()`, `AsanApplyToGlobals()`, `FindDynamicShadowStart()`, and `FlushUnneededASanShadowMemory()` under `SANITIZER_AIX`.

## Control Flow

Most hooks return immediately on AIX. `FindDynamicShadowStart()` is unreachable because AIX does not use a dynamic shadow offset. `FlushUnneededASanShadowMemory()` releases shadow pages corresponding to an application memory range.

## Dependencies

The file depends on `sanitizer_common/sanitizer_platform.h`, and on AIX builds includes `asan_mapping.h` and sanitizer internal definitions for memory/page helpers.

## Integration Points

Generic ASan runtime code calls platform hooks declared elsewhere; this file supplies the AIX definitions so the runtime links and applies AIX shadow-memory behavior.

## Risks

No-op hooks must match actual AIX requirements. The unreachable dynamic-shadow path will crash if a future AIX configuration starts using dynamic shadow offsets without updating this file.

## Test/Build Signals

AIX builds should compile this file and link ASan platform hooks. Runtime signals include ASan initialization not attempting ASLR re-exec or dynamic shadow discovery, and shadow page release working through `FlushUnneededASanShadowMemory()`.
