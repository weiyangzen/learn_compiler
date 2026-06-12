# Research: sources/linux/arch/alpha/include/asm/linkage.h

## Purpose
This header provides Alpha-specific assembly/linkage helper macros for syscall symbol aliasing.

## Important APIs/data structures
- `cond_syscall(x)`: emits a weak alias of `x` to `sys_ni_syscall`.
- `SYSCALL_ALIAS(alias, name)`: emits an alias symbol and global declaration tying one syscall entry point to another.

## Control flow
No runtime logic; these macros influence assembly emitted by syscall definition code at compile/link time.

## Dependencies
- Kernel syscall symbol conventions.

## Integration points
- Used by Alpha syscall table or syscall-definition code to express optional or aliased syscalls.

## Risks
- Incorrect aliasing would route user syscalls to the wrong implementation or to `sys_ni_syscall` unexpectedly.

## Test/build signals
- Validation is by correct syscall linkage and expected syscall-table behavior in Alpha builds.
