# Research: sources/linux/arch/sparc/kernel/systbls_64.S

## Purpose
This file defines SPARC64 syscall dispatch tables for both 32-bit compat and 64-bit native syscalls by including generated syscall table headers with different expansion rules.

## Important APIs/data structures
- Exported symbols:
  - `sys_call_table32` when `CONFIG_COMPAT` is enabled
  - `sys_call_table64`
  - alias `sys_call_table`
- Macros:
  - `__SYSCALL(nr, entry) .word entry`
  - compat phase: `__SYSCALL_WITH_COMPAT(nr, native, compat) __SYSCALL(nr, compat)`
  - native phase: `__SYSCALL_WITH_COMPAT(nr, native, compat) __SYSCALL(nr, native)`
- Generated includes: `<asm/syscall_table_32.h>` and `<asm/syscall_table_64.h>`.

## Control flow
- At assembly time, the file first emits the compat table (if configured) using compat entries from the 32-bit generated table, then emits the native 64-bit table using native entries from the 64-bit generated table.

## Dependencies
- Generated syscall table headers produced by `syscalls/Makefile`.
- Low-level assembly dispatch in `syscalls.S`, which indexes `sys_call_table32` and `sys_call_table64`.

## Integration points
- Provides the actual table symbols used by SPARC64 syscall fast paths and compat syscall tracing paths.
- The alias `sys_call_table` points at the 64-bit table for generic references.

## Risks
- Mixed compat/native generation depends on the generator correctly providing paired entries; mistakes would misroute compat syscalls silently.
- Uses `.word` entries, so table consumers must agree on symbol-width interpretation.

## Test/build signals
- Build signals include successful generation and symbol resolution for both table headers.
- Runtime validation is comprehensive syscall correctness across both 64-bit and compat 32-bit binaries.
