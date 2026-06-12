# Research: sources/linux/arch/alpha/kernel/systbls.S

## Purpose
Defines the Alpha `sys_call_table` object in assembly by expanding the generated syscall table header into a `.quad` array of entry points.

## Important APIs/Data Structures
- Global symbol: `sys_call_table`.
- Macro: `__SYSCALL(nr, entry) .quad entry`.
- Included generated headers: `asm/unistd.h` and `asm/syscall_table.h`.

## Control Flow
Assembly places `sys_call_table` in `.data`, aligns it to 8 bytes, then includes `asm/syscall_table.h`. The included file emits repeated `__SYSCALL` invocations, and this file's macro converts each one into a 64-bit function pointer slot.

## Dependencies
- The generated headers from `arch/alpha/kernel/syscalls/Makefile`.
- Assembly consumers that expect `sys_call_table` to exist with Alpha syscall ordering.

## Integration Points
- Trap/entry code for Alpha syscalls depends on the `sys_call_table` symbol.
- Build integration is indirect: Kbuild must generate `asm/syscall_table.h` before assembling this file.

## Risks
- This file is tiny, but it is completely dependent on generated-input correctness.
- Any mismatch between table generation and entry code convention would affect every syscall dispatch.

## Test/Build Signals
- Build-time success requires `asm/syscall_table.h` to exist and expand cleanly.
- Runtime signal is successful syscall dispatch across the Alpha port.
