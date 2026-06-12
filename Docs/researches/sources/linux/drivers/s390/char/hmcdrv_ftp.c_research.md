# Research: sources/linux/drivers/s390/char/hmcdrv_ftp.c

## Purpose
`hmcdrv_ftp.c` is the generic HMC drive FTP layer. It parses user command strings, selects the correct transport backend for z/VM or LPAR/KVM, serializes transfers, applies the cache layer, and exposes kernel and userspace transfer APIs.

## Important APIs/Data Structures
The key public functions are `hmcdrv_ftp_do()`, `hmcdrv_ftp_probe()`, `hmcdrv_ftp_cmd()`, `hmcdrv_ftp_startup()`, and `hmcdrv_ftp_shutdown()`. `struct hmcdrv_ftp_ops` abstracts backend startup, shutdown, and transfer callbacks. Static state consists of `hmcdrv_ftp_funcs`, `hmcdrv_ftp_mutex`, and `hmcdrv_ftp_refcnt`.

Parsing uses `hmcdrv_ftp_cmd_getid()` and `hmcdrv_ftp_parse()` to fill `struct hmcdrv_ftp_cmdspec` with command id, filename, offset, length, and buffer.

## Control Flow
Startup serializes on `hmcdrv_ftp_mutex`, selects DIAG FTP on z/VM or SCLP FTP on LPAR/KVM, starts the backend when the first user appears, and increments a reference count. Shutdown decrements the count and shuts down the backend when the final user exits.

For userspace commands, `hmcdrv_ftp_cmd()` parses `<cmd> <filename>`, allocates a DMA-capable buffer sized to the request, copies data from userspace for write-like commands, invokes `hmcdrv_ftp_do()`, and copies returned data back for read-like commands. `hmcdrv_ftp_do()` requires an active backend and dispatches through `hmcdrv_cache_cmd()`. `hmcdrv_ftp_probe()` performs a small no-op transfer to test service availability.

## Dependencies
The file depends on machine-type detection, CRC16 command hashing, user-copy helpers, page allocation, the HMC cache layer, DIAG FTP backend, and SCLP FTP backend. It exports several symbols for other kernel users.

## Integration Points
`hmcdrv_dev.c` uses `hmcdrv_ftp_cmd()` for `/dev/hmcdrv` operations. `hmcdrv_cache.c` wraps backend transfers. `diag_ftp.c` and `sclp_ftp.c` provide backend implementations selected at runtime.

## Risks
The command hash table relies on fixed command order and CRC modulo behavior; adding commands can introduce collisions. Backend functions are serialized by a global mutex and reference count, so incorrect startup/shutdown balancing can disable active transfers or leak backend state. Buffer allocation uses `get_order(len)`, making very large user lengths expensive or failure-prone. `hmcdrv_ftp_shutdown()` assumes callers only invoke it after a successful startup.

## Test/Build Signals
Build signals include CRC16, DIAG FTP, SCLP FTP, and cache symbols. Runtime validation should cover command parsing for `get`, `dir`, `nls`, `put`, `append`, and `delete`, invalid command rejection, z/VM vs LPAR/KVM backend selection, probe return normalization, user-copy fault paths, cache hits, and reference-counted startup/shutdown under multiple opens.
