# Research: sources/linux/drivers/s390/char/hmcdrv_cache.h

## Purpose
`hmcdrv_cache.h` declares the HMC drive FTP cache layer. It provides the default cache-size constant, backend callback type, and lifecycle/dispatch functions used by the generic HMC FTP implementation.

## Important APIs/Data Structures
`HMCDRV_CACHE_SIZE_DFLT` defaults to half of the maximum page-order allocation. `hmcdrv_cache_ftpfunc` describes a backend transfer function taking a `struct hmcdrv_ftp_cmdspec` and optional file-size output. The declared functions are `hmcdrv_cache_cmd()`, `hmcdrv_cache_startup()`, and `hmcdrv_cache_shutdown()`.

## Control Flow
The header has no runtime flow. Its declarations support the sequence of cache startup during HMC FTP/module initialization, per-command cache dispatch around backend transfers, and cache shutdown during final teardown.

## Dependencies
It includes `linux/mmzone.h` for `MAX_ORDER_NR_PAGES` and `hmcdrv_ftp.h` for command ids and command specifications. Consumers need page-size constants and ssize_t/size_t definitions from kernel headers.

## Integration Points
`hmcdrv_cache.c` implements this interface. `hmcdrv_ftp.c` calls `hmcdrv_cache_cmd()` to wrap selected DIAG or SCLP backend operations.

## Risks
The default cache size can imply high-order allocation pressure. The callback typedef is part of the bridge between generic FTP parsing and backend transfer implementations; signature drift would break both z/VM and LPAR/KVM backend wiring.

## Test/Build Signals
Build validation is compile/link coverage of `hmcdrv_ftp.c` and `hmcdrv_cache.c`. Runtime behavior is visible through HMC FTP repeated-read latency and correct shutdown of allocated cache pages.
