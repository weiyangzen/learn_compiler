# Research: sources/gcc/libgfortran/io/fbuf.h

## Purpose
Declares the formatted-I/O buffer abstraction used by libgfortran and documents the buffer’s role in record-oriented formatted transfers.

## Important APIs and Data Structures
- `struct fbuf` with `buf`, `len`, `act`, and `pos`.
- Public internal APIs: `fbuf_init`, `fbuf_destroy`, `fbuf_reset`, `fbuf_alloc`, `fbuf_flush`, `fbuf_flush_list`, `fbuf_seek`, `fbuf_read`, `fbuf_getc_refill`.
- Inline helpers `fbuf_getc` and `fbuf_getptr`.

## Control Flow
The header itself does not implement statement logic, but its inline functions expose the expected fast paths: `fbuf_getc` returns a buffered byte when available and otherwise calls the refill helper, while `fbuf_getptr` hands back the current buffer pointer for direct consumers.

## Dependencies
- `io.h` for `gfc_unit` and `unit_mode`.

## Integration Points
Included by the formatted I/O implementation, file-positioning code, and async code where buffer state must be flushed or reset before manipulating the underlying stream.

## Risks
- Because `fbuf_getc` is inline, any structural change to `struct fbuf` or refill semantics affects all including translation units.
- The header documents subtle semantics around partial flushing and nonseekable devices; misuse by callers can desynchronize logical and physical stream positions.

## Test/Build Signals
Signals are mostly integration-oriented: callers should observe the same buffer behavior regardless of whether access goes through the inlines or the full helpers. ABI changes to `struct fbuf` would require coordinated rebuilds across all users.
