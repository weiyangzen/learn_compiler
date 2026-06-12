# Research: sources/linux/drivers/s390/char/sclp_sdias.h

## Purpose
Defines SCLP Store Data In Absolute Storage constants and SCCB/event-buffer layouts.

## Important APIs/Data Structures
Constants define event qualifiers for store data and size, data ID for FCP dump, ASA size selectors, and event status values for all stored, no data, and partial stored. `struct sdias_evbuf` carries event qualifier, data ID, event ID, ASA mode, status, block count, absolute storage address, first/last block, and data block size. `struct sdias_sccb` wraps SCCB header plus event buffer.

## Control Flow
No executable flow. The structures are populated by `sclp_sdias.c` before Write Event Data requests and read back after synchronous or asynchronous completion.

## Dependencies
Includes `sclp.h` for `struct evbuf_header` and `struct sccb_header`.

## Integration Points
Used by early SCLP detection include paths and the SDIAS implementation.

## Risks
Packed layout must match firmware. Event IDs are chosen by the implementation and must correlate responses to requests.

## Test/Build Signals
Build validates structure availability. Runtime validation is successful SDIAS response parsing and correct block-copy status interpretation.
