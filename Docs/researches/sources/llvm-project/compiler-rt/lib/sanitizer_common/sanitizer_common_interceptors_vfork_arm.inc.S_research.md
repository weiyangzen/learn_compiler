# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors_vfork_arm.inc.S

## Purpose
This 32-bit ARM Linux assembly file implements the sanitizer `vfork` wrapper without keeping live state in a stack frame across the real `vfork` call.

## Important APIs/data structures
It defines `ASM_WRAPPER_NAME(vfork)`, the `real_vfork` common symbol, and uses `COMMON_INTERCEPTOR_SPILL_AREA` plus `COMMON_INTERCEPTOR_HANDLE_VFORK`.

## Control flow
The wrapper temporarily saves `r4` and `lr`, calls the spill-area helper, restores registers, and stores the original link register off-stack. It loads the real `vfork` function pointer through a PC-relative literal and branches to it. On return, it saves the real return value, skips cleanup for the child (`r0 == 0`), and in the parent passes the old stack pointer to `COMMON_INTERCEPTOR_HANDLE_VFORK`. It then reloads `lr` from the spill area, restores `r0`, and returns through `lr`.

## Dependencies
The file is guarded by `defined(__arm__) && defined(__linux__)` and depends on `sanitizer_asm.h`, ARM calling conventions, and sanitizer trampoline macros.

## Integration points
It provides the ARM implementation used by the common interceptor assembly inclusion machinery and aliases the wrapper/trampoline to `vfork`.

## Risks
`vfork` can return twice, so any assumption about preserved stack contents is risky. PC-relative loading of `real_vfork` and correct `lr` restoration are essential for both position-independent builds and normal control return.

## Test/build signals
Build signals are ARM Linux compiler-rt assembly builds. Runtime tests should verify intercepted `vfork` under ASan/MSan/TSan-style shadow state and confirm no child-side stack use corrupts the parent continuation.
