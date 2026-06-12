# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_linux.cpp

## Purpose
Implements Linux-specific MemProf platform helpers for shadow placement, dlsym forwarding, and no-op platform interceptor/exception initialization.

## Important APIs/Data Structures
Important APIs include `InitializePlatformInterceptors`, `InitializePlatformExceptionHandlers`, `FindDynamicShadowStart`, and `MemprofDlSymNext`. The file also declares external shadow address interface state expected by sanitizer code.

## Control Flow
The flow for dynamic shadow setup asks sanitizer_common for a dynamic shadow start based on the MemProf shadow size, while `MemprofDlSymNext` forwards symbol lookup to `dlsym(RTLD_NEXT, sym)`. Platform interceptor and exception handlers currently have no extra Linux work.

## Dependencies
Depends on Linux platform guards, dynamic loader APIs, MemProf internal declarations, and sanitizer Linux/address-space helpers.

## Integration Points
Integrates with `memprof_rtl.cpp` initialization, `memprof_shadow_setup.cpp`, and interceptor code that needs the next real symbol. It is the Linux implementation of prototypes from `memprof_internal.h` and `memprof_interceptors.h`.

## Risks
Risks include unsupported OS inclusion, incorrect shadow-size assumptions, and `dlsym(RTLD_NEXT)` recursion if called during initialization without the dlsym allocator path.

## Test/Build Signals
Build signals are `SANITIZER_LINUX` gating and successful linkage with `dl` when needed. Tests should initialize MemProf on Linux, verify dynamic shadow layout, and use intercepted functions that require real-symbol lookup.

