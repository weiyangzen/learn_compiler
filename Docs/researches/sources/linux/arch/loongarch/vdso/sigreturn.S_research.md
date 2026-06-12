# Research: sources/linux/arch/loongarch/vdso/sigreturn.S

## Purpose
This assembly file implements the LoongArch vDSO signal-return trampoline for `rt_sigreturn`.

## Important APIs/data structures
- `__vdso_rt_sigreturn`.
- System call number `__NR_rt_sigreturn`.
- Macros `SYM_SIGFUNC_START` / `SYM_SIGFUNC_END`.

## Control flow
- The function loads the `rt_sigreturn` syscall number into `a7` and issues `syscall 0`.
- Control then returns through the kernel’s signal frame restoration path rather than through explicit user-space code here.

## Dependencies
- LoongArch vDSO headers, syscall number definitions, and assembly/register macros.

## Integration points
- Exported from the vDSO and referenced by the linker script as `VDSO_sigreturn`.
- Used by signal handling code to provide a user-mapped trampoline instead of requiring a userspace stub.

## Risks
- Very small but ABI-critical: wrong syscall number or calling convention would break signal return for all user processes using the vDSO trampoline.

## Test/build signals
- Runtime signal: user-space signal handlers should return correctly through the vDSO trampoline.
