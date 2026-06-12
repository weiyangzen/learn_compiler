# Research: sources/linux/drivers/s390/char/sclp_rw.h

## Purpose
Defines the SCLP read/write line-mode message structures and buffer API used by console and tty drivers.

## Important APIs/Data Structures
Packed structures `mto`, `go`, `mdb_header`, `mdb`, and `msg_buf` describe SCLP message event payloads. `struct sclp_buffer` stores list linkage, embedded SCLP request, SCCB pointer, current message/line state, retry count, formatting columns/tab width, statistics, and completion callback. `NR_EMPTY_MSG_PER_SCCB` estimates capacity.

## Control Flow
The API lifecycle is page to `sclp_make_buffer()`, repeated `sclp_write()`, `sclp_emit_buffer()` with completion callback, then `sclp_unmake_buffer()` to recover the original page.

## Dependencies
Depends on Linux lists and SCLP event/header types from including context. The implementation depends on `sclp.h`.

## Integration Points
Included by `sclp_con.c`, `sclp_tty.c`, `sclp_early_core.c`, and `sclp_rw.c`.

## Risks
The buffer descriptor is stored at the end of the same page as the SCCB, so all capacity math must preserve room for `struct sclp_buffer`. Packed firmware structures are layout-sensitive.

## Test/Build Signals
Build validates structure references and API prototypes. Runtime signals are correct page recovery, output buffer capacity accounting, and callback invocation after emit.
