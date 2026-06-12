# Research: sources/linux/arch/xtensa/include/asm/seccomp.h

## Purpose
- Binds the generic seccomp layer to the Xtensa syscall ABI by declaring the native audit architecture and syscall-count identity.

## Important APIs/Data Structures
- `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, and `SECCOMP_ARCH_NATIVE_NAME`.

## Control Flow
- The generic seccomp code reads these macros to tag filters and validate the active architecture's syscall namespace.

## Dependencies
- Depends on `asm-generic/seccomp.h` and the Xtensa `NR_syscalls` definition.

## Integration Points
- Used indirectly by ptrace, audit, and seccomp enforcement paths during syscall entry.

## Risks
- If the audit-arch value or syscall-count binding is wrong, seccomp filters can be misapplied without obvious build failures.

## Test/Build Signals
- Build signal is minimal; runtime signal is correct seccomp filter matching on Xtensa syscalls.
