# Research: sources/linux/arch/microblaze/kernel/syscall_table.S

## Purpose
Materializes the MicroBlaze syscall dispatch table in assembly from generated syscall metadata.

## Important APIs/Data Structures
Defines `sys_call_table` with `ENTRY(sys_call_table)` and maps each `__SYSCALL(nr, entry)` to a `.long entry` word by including `<asm/syscall_table.h>`.

## Control Flow
During preprocessing/assembly, the generated header expands a sequence of `__SYSCALL` invocations, each of which emits one function pointer-sized table entry.

## Dependencies
Depends on the generated `arch/.../include/generated/asm/syscall_table.h` built by `kernel/syscalls/Makefile`.

## Integration Points
Included by `entry.S` for syscall dispatch.

## Risks
If the generated header is stale or missing, syscall numbers and handlers diverge immediately at runtime.

## Test/Build Signals
Primary build signal is successful generation and inclusion of `syscall_table.h`.
