# Research: sources/llvm-project/compiler-rt/lib/xray/xray_defs.h

## Purpose

`xray_defs.h` centralizes small XRay-specific portability macros used by runtime files to control instrumentation and thread-local alignment.

## Important APIs and Data Structures

`XRAY_NEVER_INSTRUMENT` expands to `__attribute__((xray_never_instrument))` when XRay is supported and to nothing otherwise. `XRAY_TLS_ALIGNAS(x)` expands to `alignas(x)` except on NetBSD, where thread-local alignment is disabled. `XRAY_HAS_TLS_ALIGNAS` records whether aligned TLS is available.

## Control Flow

There is no runtime control flow. The header affects compilation: hot runtime functions and constructors/destructors mark themselves never-instrumented to avoid recursive XRay calls, while TLS-heavy code conditionally asserts or omits alignment assumptions.

## Dependencies

The header expects build configuration macros such as `XRAY_SUPPORTED` and `SANITIZER_NETBSD` to be defined by compiler-rt's sanitizer platform configuration.

## Integration Points

Nearly every listed XRay runtime file includes this header for `XRAY_NEVER_INSTRUMENT`. FDR logging uses `XRAY_TLS_ALIGNAS` for per-thread logging data, and profiling uses the never-instrument marker on handlers and cleanup paths.

## Risks

If `XRAY_NEVER_INSTRUMENT` is unavailable or omitted from runtime hot paths, handlers can recursively instrument themselves. If TLS alignment is assumed on NetBSD, the comment indicates the runtime can segfault.

## Test and Build Signals

Build signals are successful compiler-rt XRay builds with and without `XRAY_SUPPORTED`, and NetBSD builds where aligned TLS is intentionally disabled. Runtime signals include no recursive instrumentation in XRay runtime functions.
