# Research: sources/linux/drivers/s390/char/sclp_rw.c

## Purpose
Formats and emits SCLP line-mode message buffers for console and tty output.

## Important APIs/Data Structures
Works with `struct sclp_buffer`, `struct msg_buf`, `struct mdb`, `struct go`, and `struct mto` from `sclp_rw.h`. Public APIs are `sclp_rw_init()`, `sclp_make_buffer()`, `sclp_unmake_buffer()`, `sclp_buffer_space()`, `sclp_write()`, `sclp_emit_buffer()`, and `sclp_chars_in_buffer()`.

## Control Flow
`sclp_make_buffer()` places a buffer descriptor at the end of a page and initializes the SCCB header. `sclp_write()` parses ASCII text, handles newline, alarm, tabs, form/vertical tabs, backspace, NUL termination, printable filtering, ASCII-to-EBCDIC conversion, and finalizes message text objects. `sclp_emit_buffer()` finalizes any current line, prepares a Write Event Data request, and queues it. The completion callback interprets response codes, removes processed event buffers, retries limited failures, and calls the caller callback.

## Dependencies
Depends on SCLP core request/event APIs, EBCDIC conversion, printable character checks, and page-sized SCCBs.

## Integration Points
Used by `sclp_con.c` and `sclp_tty.c` for all line-mode output. Registers send ownership for `EVTYP_MSG`.

## Risks
Formatting is stateful within each page-backed buffer. Retry count is limited to one, and response-code handling determines whether messages are retried or reported failed. NUL truncates processing.

## Test/Build Signals
Runtime signals include successful SCLP registration, correct console formatting, response `0x0020`, retry behavior for equipment checks, and buffer-space/character-count accounting.
