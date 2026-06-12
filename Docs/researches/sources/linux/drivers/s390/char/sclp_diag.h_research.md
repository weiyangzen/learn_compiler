# Research: sources/linux/drivers/s390/char/sclp_diag.h

## Purpose
Defines Diagnostic Test Event Type 7 layouts used by SCLP FTP services.

## Important APIs/Data Structures
Defines FTP load status codes, PCX communication code, route value, and `SCLP_DIAG_FTP_EVBUF_LEN`. `struct sclp_diag_ftp` carries FTP command, load flag, page size/source flags, offset, file size, length, failing/buffer addresses, ASCE, and file identifier. `struct sclp_diag_evbuf` wraps an event header, route, and model-dependent union. `struct sclp_diag_sccb` wraps SCCB header plus event buffer.

## Control Flow
No executable control flow. The structures define how `sclp_ftp.c` formats outgoing ET7 requests and parses incoming ET7 completions.

## Dependencies
Depends on Linux integer types and the SCLP event/SCCB headers available through including code.

## Integration Points
Consumed directly by `sclp_ftp.c`; indirectly implements `sclp_ftp_cmd()` for the HMC drive FTP stack.

## Risks
Packed layout must exactly match firmware expectations. The FTP file identifier field is 256 bytes here, while the public HMC FTP maximum is smaller, so implementation must keep its own length policy.

## Test/Build Signals
Build signals include successful `offsetof` use for event length and structure field resolution. Runtime signals are ET7 requests accepted and receive callbacks validating route/PCX/length.
