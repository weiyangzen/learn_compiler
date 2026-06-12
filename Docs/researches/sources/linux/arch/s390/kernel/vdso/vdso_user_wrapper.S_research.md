# Research: sources/linux/arch/s390/kernel/vdso/vdso_user_wrapper.S

## Purpose
- Exports the user-visible `__kernel_*` vDSO entry points for s390, adding a compatibility stack frame for older glibc callers and providing syscall-fallback wrappers for restart/sigreturn helpers.

## Important APIs and Data Structures
- `vdso_func` macro emits wrappers for `gettimeofday`, `clock_getres`, `clock_gettime`, and `getcpu`.
- `vdso_syscall` macro emits wrappers for `restart_syscall`, `sigreturn`, and `rt_sigreturn` that execute `svc` directly.
- Uses `STACK_FRAME_VDSO_OVERHEAD` and related frame offsets from s390 ABI headers.

## Control Flow
- For normal vDSO functions, the wrapper allocates a synthetic stack frame, saves `%r14`, clears the backchain, calls the internal `__s390_vdso_*` C implementation, restores state, and returns.
- For syscall wrappers, the symbol executes the corresponding `svc` instruction and deliberately leaves an invalid word afterward so an unexpected return is noticed.

## Dependencies
- s390 calling convention, DWARF CFI annotations, vDSO internal symbol names, and syscall numbers from `<asm/unistd.h>`.

## Integration Points
- `stacktrace.c` knows about this non-standard wrapper frame and special-cases unwinding inside the vDSO.
- `signal.c` and syscall-restart logic use the exported `__kernel_sigreturn`, `__kernel_rt_sigreturn`, and `__kernel_restart_syscall`.

## Risks
- This assembly is ABI-critical: frame layout, preserved registers, and symbol names must stay stable for libc and kernel unwinding behavior.
- The compatibility stack-frame workaround exists specifically for older glibc behavior, so removing it would regress old userspace.

## Test/Build Signals
- Runtime signals include correct libc vDSO calls, successful signal returns through the vDSO stubs, and accurate user-stack unwinds across vDSO frames.
