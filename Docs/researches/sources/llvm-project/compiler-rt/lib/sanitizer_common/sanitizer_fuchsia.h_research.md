# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_fuchsia.h

## Purpose
`sanitizer_fuchsia.h` declares Fuchsia-only sanitizer common state and hooks. It provides the small public surface needed by Fuchsia platform implementations and sanitizer runtimes.

## Important APIs/Data Structures
The header declares `MainThreadStackBase`, `MainThreadStackSize`, and `ShadowBounds`. `MemoryMappingLayoutData` stores an `InternalMmapVector<zx_info_maps_t>` plus a current index. It declares `InitShadowBounds` and the sanitizer-provided `EarlySanitizerInit` hook.

## Control Flow
There is no implementation control flow in the header. Compile-time gating exposes declarations only when `SANITIZER_FUCHSIA` is set.

## Dependencies
It includes `sanitizer_platform.h`, conditionally includes `sanitizer_common.h`, and pulls Zircon sanitizer/object syscall types from `<zircon/sanitizer.h>` and `<zircon/syscalls/object.h>`.

## Integration Points
`sanitizer_fuchsia.cpp` defines the declared globals and `InitShadowBounds`. Individual tools can define `EarlySanitizerInit` to run tool-specific initialization from the Fuchsia startup hook before module constructors.

## Risks
The header is unavailable on non-Fuchsia builds by design. Fuchsia tools that rely on `EarlySanitizerInit` must ensure a definition exists. Consumers must not use `ShadowBounds` before the sanitizer explicitly initializes it.

## Test/Build Signals
Fuchsia builds validate Zircon type availability and hook linkage. Tool startup tests should confirm stack globals and shadow bounds are initialized at the expected time.
