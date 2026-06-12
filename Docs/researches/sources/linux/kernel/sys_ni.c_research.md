# Research: sources/linux/kernel/sys_ni.c

## Purpose
`sys_ni.c` supplies fallback "not implemented" syscall definitions. Optional syscalls that are not linked by a configuration resolve to weak aliases returning `-ENOSYS`.

## Important APIs/data structures
- `asmlinkage long sys_ni_syscall(void)` is the common fallback returning `-ENOSYS`.
- `COND_SYSCALL(name)` defaults to `cond_syscall(sys_##name)`.
- `COND_SYSCALL_COMPAT(name)` defaults to `cond_syscall(compat_sys_##name)`.
- The long ordered list of `COND_SYSCALL*()` entries mirrors generic syscall numbering, architecture-specific syscalls, deprecated syscalls, time32 variants, and obsolete compatibility entry points.

## Control flow
The file has no runtime dispatch beyond the fallback function. At build and link time, `cond_syscall()` arranges for missing syscall symbols to point at `sys_ni_syscall`; implemented syscalls override the weak fallback with real definitions.

## Dependencies
It includes low-level linkage and errno headers plus `asm/unistd.h`. When `CONFIG_ARCH_HAS_SYSCALL_WRAPPER` is set, architecture-provided syscall wrapper definitions may override the `COND_SYSCALL` macros.

## Integration points
Architecture syscall tables and generated syscall metadata depend on these fallbacks so optional features can be disabled without leaving unresolved symbols. Compat syscall tables use the `COND_SYSCALL_COMPAT` entries.

## Risks
Ordering matters for maintainability because the list is expected to match `include/uapi/asm-generic/unistd.h` before architecture-specific and obsolete groups. Missing a new optional syscall can cause link failures on configurations that omit the feature. Incorrect compat coverage can break 32-bit userspace on 64-bit kernels. The local source has a duplicated comment near `kcmp`, which is harmless but signals local source churn.

## Test/build signals
Build coverage is broad because many configurations intentionally compile out optional syscall providers. Runtime tests should observe `-ENOSYS` for disabled features and normal behavior when the real implementation is linked.
