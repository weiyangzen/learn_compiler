# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors_vfork_loongarch64.inc.S

## Purpose
This LoongArch64 Linux wrapper intercepts `vfork` and performs parent-side sanitizer shadow cleanup without relying on a persistent stack frame across the real call.

## Important APIs/data structures
It defines `ASM_WRAPPER_NAME(vfork)`, hides `COMMON_INTERCEPTOR_SPILL_AREA` and `real_vfork`, and uses `COMMON_INTERCEPTOR_HANDLE_VFORK` for post-`vfork` parent handling.

## Control flow
The wrapper allocates a temporary 16-byte stack slot to save `$ra`, calls the spill-area helper, restores the temporary state, and stores `$ra` off-stack. It loads `real_vfork` with `la.local`, indirect-calls it, then saves `$a0`. If `$a0` is zero, it jumps to exit for the child. Otherwise it passes the old stack pointer to `COMMON_INTERCEPTOR_HANDLE_VFORK`, restores `$ra` from the spill area, reloads `$a0`, deallocates the temporary stack slot, and returns.

## Dependencies
The file is enabled for `__loongarch_lp64` Linux and depends on `sanitizer_asm.h`, LoongArch64 calling conventions, local symbol addressing, and sanitizer assembly trampoline macros.

## Integration points
It supplies the LoongArch64 architecture body for the common `vfork` interceptor and exposes the standard trampoline alias.

## Risks
The code path is short but ABI-sensitive. Incorrect `$ra` spill/restore or stack adjustment can break both child and parent returns. The comments use generic `vfork` semantics; tests are needed because architecture-specific toolchain behavior can vary.

## Test/build signals
Signals include LoongArch64 Linux compiler-rt assembly builds and sanitizer `vfork` tests that confirm parent-only cleanup and preservation of `$a0` return values.
