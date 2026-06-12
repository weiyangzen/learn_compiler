# Research: sources/linux/arch/arc/kernel/sys.c

## Purpose
Defines the ARC syscall dispatch table by wiring architecture-specific wrappers and the generated syscall list into `sys_call_table`.

## Important APIs/Data Structures
- `void *sys_call_table[NR_syscalls]` is the core exported table consumed by low-level syscall entry code.
- Macro remaps bind ARC ABI needs to wrapper implementations: `sys_clone_wrapper`, `sys_clone3_wrapper`, and `sys_mmap_pgoff`.

## Control Flow
- All entries are first initialized to `sys_ni_syscall`.
- `asm/syscall_table_32.h` is then expanded with `__SYSCALL` to populate supported syscalls by number.

## Dependencies
- Depends on generated/arch syscall headers: `asm/syscalls.h` and `asm/syscall_table_32.h`.
- Uses generic syscall declarations from `<linux/syscalls.h>` and numbering from `<linux/unistd.h>`.

## Integration Points
- Consumed by ARC exception/entry code when a system call trap is decoded.
- Wrapper selection ensures user ABI details match generic kernel implementations.

## Risks
- Table shape must exactly match `NR_syscalls`; mismatches create silent misdispatch.
- Wrapper aliases are architecture policy, so ABI changes to clone/mmap paths require synchronized updates here.

## Test/Build Signals
- Compile-time signal is successful preprocessing of `asm/syscall_table_32.h`.
- Runtime signal is correct syscall dispatch for clone/clone3/mmap2 on ARC user space.
- Any missing symbol in wrapper aliases fails at link time.
