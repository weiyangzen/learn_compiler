# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors_vfork_x86_64.inc.S

## Purpose
This x86_64 Linux assembly wrapper intercepts `vfork` and avoids keeping the original return address on the stack across the real `vfork` call.

## Important APIs/data structures
The wrapper exports `ASM_WRAPPER_NAME(vfork)`, defines storage for `_ZN14__interception10real_vforkE`, uses `_CET_ENDBR`, and calls `COMMON_INTERCEPTOR_SPILL_AREA` plus `COMMON_INTERCEPTOR_HANDLE_VFORK`.

## Control flow
The wrapper saves `%rcx`, calls the spill-area helper, pops the caller return address into `%rdi`, and stores it off-stack. It calls real `vfork` through RIP-relative indirection. After return, it saves `%rcx` and `%rax`, reloads the original return address into the rebuilt stack frame, and skips cleanup for the child (`%rax == 0`). In the parent, it passes the old stack location in `%rdi` to the handler, then restores `%rax` and returns.

## Dependencies
The file is guarded by `__x86_64__` Linux and depends on `sanitizer_asm.h`, AT&T syntax, x86_64 System V ABI details, CET support macros, PLT calls, and sanitizer trampoline macros.

## Integration points
It supplies the x86_64 `vfork` interceptor body and trampoline alias used by sanitizer common interceptors.

## Risks
The stack layout is deliberately unusual because `vfork` may clobber the interceptor frame. Any offset error can return to the wrong address. CET entry markers and PLT usage must remain compatible with supported assemblers/linkers.

## Test/build signals
Signals include x86_64 Linux sanitizer builds, CET-enabled configurations, PIE/shared runtime coverage, and runtime `vfork` tests that validate parent cleanup and unchanged child semantics.
