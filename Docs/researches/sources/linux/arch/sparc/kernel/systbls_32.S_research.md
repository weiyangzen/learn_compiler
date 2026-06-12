# Research: sources/linux/arch/sparc/kernel/systbls_32.S

## Purpose
This file defines the native 32-bit SPARC syscall dispatch table in assembly by including the generated syscall table header.

## Important APIs/data structures
- Exported table symbol: `sys_call_table`.
- Macros:
  - `__SYSCALL(nr, entry) .long entry`
  - `__SYSCALL_WITH_COMPAT(nr, native, compat) __SYSCALL(nr, native)`
- Included generator output: `<asm/syscall_table_32.h>`.

## Control flow
- No runtime control flow exists here. At assembly time, the included generated header expands into a sequence of `.long` entries under `sys_call_table`.

## Dependencies
- Generated header `asm/syscall_table_32.h` produced by the syscall makefile machinery.
- Assembly consumers such as low-level syscall entry code expecting `sys_call_table`.

## Integration points
- Used by 32-bit SPARC syscall dispatch logic in trap/entry assembly.
- The `__SYSCALL_WITH_COMPAT` macro collapses compat/native distinction because this table is already native 32-bit.

## Risks
- Entirely build-generated content dependent; incorrect generation or ordering breaks all syscall dispatch.
- Table width is `.long`, matching 32-bit entry references and ABI assumptions.

## Test/build signals
- Build signal is successful inclusion of the generated header and emission of `sys_call_table`.
- Runtime validation is broad syscall correctness on 32-bit SPARC.
