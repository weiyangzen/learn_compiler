# Research: sources/linux/arch/sh/kernel/syscalls_32.S

## Purpose
Defines the 32-bit SH syscall table in assembly.

## Important APIs/Data Structures
- Key entry labels: `sys_call_table`

## Control Flow
The file includes the generated syscall table definitions and emits ENTRY(sys_call_table), which materializes the ordered function-pointer array used by the syscall entry path.

## Dependencies
- Included headers indicate dependencies on `linux/sys.h`, `linux/linkage.h`, `asm/syscall_table.h`.

## Integration Points
Consumed directly by entry-common.S system_call dispatch and paired with wrappers in sys_sh.c and sys_sh32.c.

## Risks
Table ordering is pure ABI. Any index drift changes the meaning of syscall numbers for all userspace programs.

## Test/Build Signals
- Build signal is successful assembly of sys_call_table with the included generated metadata. Runtime signal is correct syscall dispatch by number from 32-bit SH userspace.
- Assembly-specific signal: the named ENTRY labels must assemble and link at the expected addresses.
