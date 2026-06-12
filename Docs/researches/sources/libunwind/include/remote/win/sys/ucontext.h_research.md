# Research: sources/libunwind/include/remote/win/sys/ucontext.h

## Purpose
Provides an opaque `ucontext_t` substitute for MSVC cross-builds, sized to match specific Linux target ABIs closely enough for copying or storage in remote-only configurations.

## Important APIs/Data Structures
- `SIZEOF_UCONTEXT` is selected for Linux `__x86_64__`, `__aarch64__`, or `__arm__`.
- `ucontext_t` is modeled as `uint8_t content[SIZEOF_UCONTEXT]`.
- For AArch64 builds, placeholder typedefs `sigset_t` and `stack_t` are introduced and `__reserved` is undefined to avoid Windows SDK conflicts.

## Control Flow
Compile-time control flow selects a known size or emits `#error` if no size is available for the requested target.

## Dependencies
- `_MSC_VER` guard restricts use to Windows-targeted builds.
- Includes `<inttypes.h>`.

## Integration Points
- Remote-unwinding code that only needs to pass around or memcpy a `ucontext_t` can compile without native Unix headers.
- Architecture-specific local-only context helpers should not rely on the opaque byte array for named field access.

## Risks
- The file explicitly warns that size-only modeling may be insufficient if code depends on members, casts, or alignment.
- Only a small set of Linux target layouts are supported.
- The AArch64 conflict workaround indicates tight coupling to SDK macro behavior.

## Test/Build Signals
- Build signal: supported target combinations compile; unsupported ones fail immediately.
- Runtime signal: any code using the opaque context only for storage or transfer preserves the expected byte size across interfaces.
