# Research: sources/linux/drivers/s390/char/sclp_sdias.c

## Purpose
Implements SCLP Store Data In Absolute Storage support for copying FCP dump data from HSA during dump IPL.

## Important APIs/Data Structures
Uses global `sclp_sdias_sccb`, cached `sdias_evbuf`, completions `evbuf_accepted` and `evbuf_done`, and mutex `sdias_mutex`. Public APIs are `sclp_sdias_blk_count()`, `sclp_sdias_copy()`, and `sclp_sdias_init()`.

## Control Flow
Initialization runs only for dump IPL, allocates a DMA SCCB, registers debug tracing, and tries synchronous then asynchronous SDIAS registration. Request sending retries `sclp_add_request()` up to `SDIAS_RETRIES`, waits for event-buffer acceptance, then either copies the response from the submitted SCCB or waits for a receive callback. Block count sends a SIZE request; copy sends STORE_DATA with destination physical address, block range, and 64-bit ASA.

## Dependencies
Depends on SCLP event registration, completions, scheduler timeouts, dump IPL detection, s390 debug features, and SDIAS layouts from `sclp_sdias.h`.

## Integration Points
Used by dump handling code to determine HSA block count and copy dump data.

## Risks
The implementation is explicitly non-reentrant and guarded by `sdias_mutex`. Completion objects are global and must not be reused concurrently. Long retry loops can delay dump processing.

## Test/Build Signals
Runtime signals include `dump_sdias` debug events, successful sync or async registration, nonzero block count, accepted event-buffer flag, and event statuses all/part stored.
