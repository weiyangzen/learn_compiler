# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors_vfork_aarch64.inc.S

## Purpose
This Linux AArch64 assembly wrapper intercepts `vfork` while avoiding a normal stack frame that could be clobbered by child-side execution before the parent resumes.

## Important APIs/data structures
The wrapper defines `ASM_WRAPPER_NAME(vfork)` and references the interception global `_ZN14__interception10real_vforkE`. It uses `COMMON_INTERCEPTOR_SPILL_AREA` to save the return address off-stack and calls `COMMON_INTERCEPTOR_HANDLE_VFORK` in the parent process.

## Control flow
The wrapper signs and saves `x30`, obtains the spill area, stores the return address there, then indirect-calls the real `vfork`. After the real call returns, it saves the return value, checks whether `x0` is zero, and only in the parent calls `COMMON_INTERCEPTOR_HANDLE_VFORK` with the stack position that needs shadow cleanup. Finally it restores `x30`, authenticates it, restores `x0`, and returns.

## Dependencies
It is enabled only for `__aarch64__` Linux. It depends on `sanitizer_asm.h`, `builtins/assembly.h`, sanitizer trampoline macros, and AArch64 pointer-authentication hints plus `GNU_PROPERTY_BTI_PAC_GCS`.

## Integration points
The common interceptor runtime links this architecture-specific wrapper into the `vfork` interception path and emits trampoline aliases for the public symbol.

## Risks
The wrapper must preserve ABI state without relying on a child-clobberable frame. Return-address spill, PAC/BTI annotations, and parent-only shadow cleanup are all architecture-sensitive; small assembly mistakes can break `vfork` semantics or control-flow integrity.

## Test/build signals
Signals include AArch64 Linux compiler-rt builds, sanitizer `vfork` interceptor tests, PAC/BTI-enabled builds, and runtime checks that parent shadow stack cleanup happens while child return behavior remains correct.
