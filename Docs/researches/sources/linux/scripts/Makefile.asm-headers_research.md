# Research: sources/linux/scripts/Makefile.asm-headers

## Purpose
`Makefile.asm-headers` generates architecture `include/generated/(uapi/)asm` headers, including wrappers for `asm-generic` headers and syscall-number/table headers from syscall tables.

## Important APIs/data structures
Key variables include `generic-y`, `mandatory-y`, `generated-y`, `syscall-y`, `syscall_abis_*`, `syscalltbl`, `syshdr`, and `systbl`. Commands include wrapper generation, `syscallhdr.sh`, and `syscalltbl.sh`.

## Control flow
The makefile includes architecture syscall overrides and Kbuild metadata, warns about redundant generic headers, adds mandatory fallbacks, removes stale wrappers, and builds generated headers from generic headers or syscall tables.

## Dependencies
It depends on `scripts/syscall.tbl`, `scripts/syscallhdr.sh`, `scripts/syscalltbl.sh`, architecture `Makefile.syscalls`, and `asm-generic` headers.

## Integration points
It feeds generated asm headers into kernel and UAPI header trees for architectures that share generic definitions or generated syscall metadata.

## Risks
Redundant or stale header declarations can create confusing wrapper behavior. Incorrect ABI lists can generate wrong syscall macros or tables.

## Test/build signals
Expected signals are generated wrapper headers, `unistd_*.h`, optional compat headers, and `syscall_table_*.h` with `.cmd` dependency files.
