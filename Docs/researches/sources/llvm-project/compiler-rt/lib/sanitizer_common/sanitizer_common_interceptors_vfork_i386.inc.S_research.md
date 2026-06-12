# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors_vfork_i386.inc.S

## Purpose
This i386 Linux assembly wrapper intercepts `vfork` while preserving the original return address outside the stack frame that `vfork` child execution can overwrite.

## Important APIs/data structures
The wrapper exports `ASM_WRAPPER_NAME(vfork)`, uses `_CET_ENDBR` for CET-enabled builds, stores `_ZN14__interception10real_vforkE`, and calls `COMMON_INTERCEPTOR_SPILL_AREA` and `COMMON_INTERCEPTOR_HANDLE_VFORK`.

## Control flow
The wrapper reserves temporary stack space, calls the spill-area helper, copies the original return address from the caller frame into the spill area, and tears down that frame before calling real `vfork` through the GOT. After return, it rebuilds a small frame, saves `%ebx` and the return value, forms the GOT address, restores the original return address from the spill area, and calls `COMMON_INTERCEPTOR_HANDLE_VFORK` only when `%eax != 0` in the parent. It then restores `%eax` and `%ebx` and returns.

## Dependencies
It is guarded by `__i386__` Linux and depends on `sanitizer_asm.h`, AT&T syntax, x86 PIC/GOT conventions, CET macros, and sanitizer trampoline definitions.

## Integration points
The wrapper is linked as the sanitizer-specific i386 `vfork` interceptor and trampoline alias.

## Risks
i386 PIC register handling is fragile; `%ebx` must be restored correctly. Stack offsets are hand-coded and depend on exact pushes/subtractions. Incorrect parent detection would either miss shadow cleanup or run it in the child.

## Test/build signals
Signals include i386 Linux sanitizer builds, PIE and non-PIE coverage, CET-enabled assembly acceptance, and `vfork` interceptor runtime tests that validate parent cleanup and return value preservation.
