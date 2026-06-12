# Research: sources/linux/arch/m68k/kernel/syscalltable.S

## Purpose
This assembly file defines the m68k syscall dispatch table object and connects it to the generated syscall-table header.

## Important APIs/data structures
The main symbol is `sys_call_table`. The local `__SYSCALL(nr, entry)` macro emits one `.long entry` per syscall. Non-MMU builds alias `sys_mmap2` to `sys_mmap_pgoff`.

## Control flow
There is no dynamic control flow here. At build time, the assembler includes `<asm/syscall_table.h>`, which expands into the ordered list of syscall entry pointers stored in `.rodata` under `sys_call_table`.

## Dependencies
It depends on `<linux/linkage.h>` and the generated `<asm/syscall_table.h>` from `kernel/syscalls/Makefile`.

## Integration points
Low-level system-call entry code indexes this table. `sys_m68k.c`, `process.c`, and generic syscall implementations contribute many of the referenced handlers.

## Risks
This table is pure ABI surface: ordering or conditional aliasing mistakes would misdispatch syscalls globally. The non-MMU `sys_mmap2` alias is a noteworthy configuration-specific behavior.

## Test/build signals
Successful assembly and linkage against the generated header are the immediate signals. Runtime validation is simply correct syscall dispatch.
