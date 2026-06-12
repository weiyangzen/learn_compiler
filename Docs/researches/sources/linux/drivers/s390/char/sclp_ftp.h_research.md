# Research: sources/linux/drivers/s390/char/sclp_ftp.h

## Purpose
Declares the SCLP ET7 FTP backend interface for HMC drive FTP operations.

## Important APIs/Data Structures
Includes `hmcdrv_ftp.h` for `struct hmcdrv_ftp_cmdspec`. Declares `sclp_ftp_startup()`, `sclp_ftp_shutdown()`, and `sclp_ftp_cmd(const struct hmcdrv_ftp_cmdspec *ftp, size_t *fsize)`.

## Control Flow
The header notes that exported functions are not reentrant. A caller starts the backend, serializes calls to `sclp_ftp_cmd()`, optionally obtains file size, and shuts down the backend.

## Dependencies
Depends on the HMC FTP command descriptor contract and the implementation's SCLP ET7 event support.

## Integration Points
Bridges the generic HMC drive FTP API to the SCLP-specific implementation in `sclp_ftp.c`.

## Risks
Non-reentrancy is a key semantic requirement that the type system does not enforce. Callers must provide locking and valid kernel buffers.

## Test/Build Signals
Build signals are prototype compatibility with `sclp_ftp.c` and HMC FTP users. Runtime signals are backend startup success and command byte counts/errno.
