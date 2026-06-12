# Research: sources/linux/drivers/s390/char/sclp_ftp.c

## Purpose
Implements SCLP Diagnostic Test Event Type 7 FTP services used by the HMC drive stack on LPAR.

## Important APIs/Data Structures
Uses `struct hmcdrv_ftp_cmdspec`, `struct sclp_diag_sccb`, and global receive completion state `sclp_ftp_ldflg`, `sclp_ftp_fsize`, and `sclp_ftp_length`. Public APIs are `sclp_ftp_startup()`, `sclp_ftp_shutdown()`, and `sclp_ftp_cmd()`.

## Control Flow
Startup registers send and receive ownership for `EVTYP_DIAG_TEST`. `sclp_ftp_cmd()` initializes receive completion, sends an ET7 SCCB via `sclp_ftp_et7()`, waits for the asynchronous receive event, and maps load flags to byte count or errno. `sclp_ftp_et7()` builds the diagnostic event, submits Write Event Data, waits for transmit acceptance, and validates processed-buffer and response code. The receiver copies status, file size, and length from the core-owned event page before completing waiters.

## Dependencies
Depends on SCLP core registration/request APIs, diagnostic ET7 layouts, EBCDIC/sysinfo for debug, completions, physical address translation, and HMC FTP command definitions.

## Integration Points
Provides the SCLP backend declared in `sclp_ftp.h` and consumed by the HMC drive FTP abstraction.

## Risks
The file documents non-reentrancy; callers must serialize. There is no cancel path for ET7 transfers, so waits are unconditional after acceptance. Global receive state would corrupt concurrent commands.

## Test/Build Signals
Runtime signals include SCLP registration success, transmit completion, receive completion, accepted response low byte `0x20`, and errno mapping for load flags.
