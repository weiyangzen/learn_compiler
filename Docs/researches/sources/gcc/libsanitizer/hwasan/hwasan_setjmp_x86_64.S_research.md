# Research: sources/gcc/libsanitizer/hwasan/hwasan_setjmp_x86_64.S

## Purpose
Supplies the x86_64 `setjmp`/`sigsetjmp` interceptor in assembly so HWASan can capture the caller's preserved context without disturbing return address or stack state.

## Important APIs/data structures
Exports wrapped `setjmp` and `sigsetjmp` symbols plus sanitizer interceptor trampolines and `_setjmp`/`__sigsetjmp` aliases. The relevant state layout is the platform jump buffer storage for preserved registers `rbx`, `rbp`, `r12-r15`, caller stack pointer, and caller return address.

## Control flow
`setjmp` zeroes `%esi` and jumps into the shared `sigsetjmp` implementation label. `sigsetjmp` saves callee-saved registers into the buffer, computes the caller-frame stack pointer with `lea 8(%rsp)`, stores the caller return address from `(%rsp)`, then jumps to `__sigjmp_save`. The wrapper never creates its own stack frame.

## Dependencies
Compiled only under `HWASAN_WITH_INTERCEPTORS` and `__x86_64__`. Uses sanitizer assembly macros for symbol naming, trampolines, and CET end-branch markers. The comments explicitly note Intel CET is not fully handled yet.

## Integration points
Part of the same longjmp interception chain as the AArch64 and RISCV64 variants. The implementation hands off to `__sigjmp_save` in interceptor code and relies on higher-level HWASan logic for stack tag clearing after non-local jumps.

## Risks
The routine is intentionally minimal and ABI-dependent. Any change in jump-buffer slot expectations, return-address handling, or CET requirements can invalidate the saved context. The TODO about Intel CET is a concrete compatibility risk on hardened x86_64 environments.

## Test/build signals
Build gating and trampoline generation are the main signals. There are no embedded assertions, so confidence comes from successful assembly on x86_64 and working interceptor linkage against `__sigjmp_save`.
