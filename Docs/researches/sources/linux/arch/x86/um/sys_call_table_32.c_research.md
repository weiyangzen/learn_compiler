# Research: sources/linux/arch/x86/um/sys_call_table_32.c

## Purpose
- Implements x86 runtime, tooling, or UML behavior scoped to `sources/linux/arch/x86/um/sys_call_table_32.c`.

## Important APIs/Data Structures
- Key local symbols: sys_iopl, sys_ioperm, sys_vm86old, sys_vm86, __SYSCALL_WITH_COMPAT, __SYSCALL_NORETURN, __SYSCALL
- Preprocessor-visible definitions include: sys_iopl, sys_ioperm, sys_vm86old, sys_vm86, __SYSCALL_WITH_COMPAT, __SYSCALL_NORETURN, __SYSCALL, __SYSCALL
- Exposed or relied-on interfaces are informed by includes such as: linux/linkage.h, linux/sys.h, linux/cache.h, asm/syscall.h, asm/syscalls_32.h, asm/syscalls_32.h

## Control Flow
- Primary callable units include: sys_iopl, sys_ioperm, sys_vm86old, sys_vm86, __SYSCALL_WITH_COMPAT, __SYSCALL_NORETURN, __SYSCALL

## Dependencies
- Direct includes: linux/linkage.h, linux/sys.h, linux/cache.h, asm/syscall.h, asm/syscalls_32.h, asm/syscalls_32.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Notable local entry points or exported helpers include: sys_iopl, sys_ioperm, sys_vm86old, sys_vm86, __SYSCALL_WITH_COMPAT, __SYSCALL_NORETURN

## Risks
- Behavior depends on architecture-specific invariants that are not strongly guarded by generic kernel abstractions.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
