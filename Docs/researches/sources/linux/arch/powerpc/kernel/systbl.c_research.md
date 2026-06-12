# Research: sources/linux/arch/powerpc/kernel/systbl.c

## Purpose
Defines the architecture syscall dispatch tables by including generated headers for the active PowerPC ABI set.

## Important APIs/data structures
- `const syscall_fn sys_call_table[]`: native dispatch table.
- `const syscall_fn compat_sys_call_table[]`: compat dispatch table under `CONFIG_COMPAT`.
- Macro reshaping:
  `__SYSCALL_WITH_COMPAT` and `__SYSCALL` are redefined so the generated headers expand into table initializers.

## Control flow
- At compile time, the file includes either `asm/syscall_table_64.h` or `asm/syscall_table_32.h` to materialize `sys_call_table[]`.
- Under compat support, it remaps `__SYSCALL_WITH_COMPAT` to choose compat entries and includes `asm/syscall_table_32.h` again to build `compat_sys_call_table[]`.
- There is no runtime logic beyond table lookup by the syscall exception path.

## Dependencies
- Generated syscall table headers from `arch/powerpc/kernel/syscalls/Makefile`.
- `syscall_fn` type and syscall declarations from kernel headers.

## Integration points
- `system_call_exception()` indexes into these arrays to dispatch native and compat syscalls.
- The generated table content reflects `syscall.tbl` and the wrappers implemented in `syscalls.c` / `sys_ppc32.c`.

## Risks
- Because the file is almost entirely generated-header driven, stale or incorrect generated headers immediately alter syscall dispatch.
- On non-wrapper builds, function-pointer coercion hides type differences intentionally; table content must therefore be generator-correct.

## Test/build signals
- Build signals:
  successful inclusion of generated syscall tables is the main signal.
- Useful validation:
  compile with and without compat support and basic syscall smoke tests across native and compat ABIs.
