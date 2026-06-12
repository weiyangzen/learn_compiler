# Research: sources/linux/fs/pstore/internal.h

## Purpose
`internal.h` is the private interface shared by pstore core files and optional frontends. It centralizes internal declarations and provides compile-time stubs when ftrace or pmsg support is disabled.

## Important APIs/Data Structures
The header declares `kmsg_bytes`, `psinfo`, `pstore_set_kmsg_bytes()`, `pstore_get_records()`, `pstore_get_backend_records()`, `pstore_put_backend_records()`, `pstore_mkfile()`, `pstore_record_init()`, `pstore_init_fs()`, and `pstore_exit_fs()`. Optional ftrace declarations include `decode_ip()`, `pstore_register_ftrace()`, `pstore_unregister_ftrace()`, and `pstore_ftrace_combine_log()`. Optional pmsg declarations include register/unregister helpers.

## Control Flow
There is no runtime control flow in the header beyond inline stubs. Its preprocessor flow chooses real declarations under `CONFIG_PSTORE_FTRACE` or `CONFIG_PSTORE_PMSG`; otherwise it supplies no-op or identity behavior so core code can call the helpers unconditionally.

## Dependencies
It includes basic kernel types, time, and pstore public definitions. It relies on the pstore Makefile to include optional implementation objects only when their config symbols are active.

## Integration Points
`platform.c`, `inode.c`, `ftrace.c`, `pmsg.c`, and the RAM backend use this header to share the active backend pointer, record initialization, filesystem population, and optional frontend registration paths.

## Risks
Stub behavior must match caller expectations. For example, ftrace log combination with ftrace disabled returns zero and clears destination size, which affects backends that attempt to combine per-CPU logs. The global `psinfo` declaration also makes initialization order and locking discipline important.

## Test/Build Signals
Build coverage should include pstore with and without `CONFIG_PSTORE_FTRACE` and `CONFIG_PSTORE_PMSG`. Missing-symbol failures in those combinations would indicate that stubs or object selection no longer match call sites.
