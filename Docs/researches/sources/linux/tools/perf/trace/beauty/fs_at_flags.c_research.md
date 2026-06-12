# Research: sources/linux/tools/perf/trace/beauty/fs_at_flags.c

## Purpose
This file formats `AT_*` filesystem flags and provides a special formatter for `faccessat2` flags where `AT_EACCESS` reuses a value that has a different name in the generic table.

## Important APIs/data structures
It includes generated `fs_at_flags_array.c` and defines `strarray__fs_at_flags` with prefix `AT_`. Public formatters are `syscall_arg__scnprintf_fs_at_flags()` and `syscall_arg__scnprintf_faccessat2_flags()`.

## Control flow
The generic formatter delegates directly to `strarray__scnprintf_flags()`. The `faccessat2` formatter first checks `AT_EACCESS`, appends `EACCESS` with optional prefix, clears that bit, and then formats remaining flags through the generic string array.

## Dependencies
It depends on `beauty.h`, `<linux/fcntl.h>`, `<linux/log2.h>`, generated flag arrays, and a fallback local definition of `AT_EACCESS` for older headers.

## Integration points
`beauty.h` exposes these as `SCA_FS_AT_FLAGS` and `SCA_FACCESSAT2_FLAGS`. Syscall argument tables attach them to at-family syscalls and `faccessat2`.

## Risks
Several `AT_*` values are syscall-specific or masks rather than simple bits, so the generator and special cases must remain aligned with Linux UAPI semantics. Without the `AT_EACCESS` special case, faccessat2 output would use the wrong symbolic name.

## Test/build signals
Build success requires the generated array. Runtime validation is correct symbolic formatting of at flags, especially `AT_EACCESS` for `faccessat2`.
