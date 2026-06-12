# Research: sources/linux/drivers/s390/char/hmcdrv_ftp.h

## Purpose
Defines the public HMC drive FTP interface used by the HMC drive block/cache/device stack and by the SCLP ET7 implementation. It describes command IDs, transfer limits, and entry points for probing, startup, shutdown, direct command execution, and command-string mediated transfers.

## Important APIs/Data Structures
`HMCDRV_FTP_FIDENT_MAX` limits path identifiers to 192 bytes including termination. `enum hmcdrv_ftp_cmdid` covers NOOP, GET, PUT, APPEND, DIR, NLIST, DELETE, and CANCEL. `struct hmcdrv_ftp_cmdspec` carries command ID, file offset, ASCII filename, 4K-aligned kernel transfer buffer, and transfer length. APIs are `hmcdrv_ftp_startup()`, `hmcdrv_ftp_shutdown()`, `hmcdrv_ftp_probe()`, `hmcdrv_ftp_do()`, and `hmcdrv_ftp_cmd()`.

## Control Flow
The header does not implement flow, but establishes a command descriptor pattern: callers construct `hmcdrv_ftp_cmdspec`, pass it to the active backend, and receive a byte count or negative errno.

## Dependencies
Depends only on Linux type definitions for `size_t`, `loff_t`, user/kernel pointer annotations, and standard errno-style return conventions.

## Integration Points
`sclp_ftp.h` includes this header to expose the SCLP ET7 backend. `hmcdrv_mod.c` uses the higher-level startup/probe functions. Device and cache layers outside this file consume `hmcdrv_ftp_cmd()`.

## Risks
The descriptor assumes caller-enforced buffer alignment and lifetime. Filename length and pointer address space must be validated by implementations, not by this header.

## Test/Build Signals
Build failures would show as missing prototypes or mismatched command IDs between HMC drive modules and SCLP FTP. Runtime signals are negative errno from probe or command calls.
