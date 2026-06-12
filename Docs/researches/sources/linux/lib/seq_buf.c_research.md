# Research: sources/linux/lib/seq_buf.c

## Purpose
`seq_buf.c` provides append-only formatting helpers for `struct seq_buf`, a fixed-size in-memory buffer descriptor similar to `seq_file` but useful outside file reads. It centralizes safe formatted output, raw memory output, path formatting, user copies, and hex dumps.

## Important APIs/Data Structures
- `struct seq_buf` carries `buffer`, `size`, and current `len`; overflow state is managed through helpers from `linux/seq_buf.h`.
- Formatting APIs include `seq_buf_vprintf()`, `seq_buf_printf()`, and optional `seq_buf_bprintf()`.
- Append APIs include `seq_buf_puts()`, `seq_buf_putc()`, `seq_buf_putmem()`, and `seq_buf_putmem_hex()`.
- Output APIs include `seq_buf_print_seq()`, `seq_buf_do_printk()`, `seq_buf_to_user()`, `seq_buf_path()`, and `seq_buf_hex_dump()`.

## Control Flow
Most writers check capacity with `seq_buf_can_fit()` or remaining size, copy/format into `buffer + len`, and advance `len` only on success. On overflow they call `seq_buf_set_overflow()` and return `-1`. `seq_buf_do_printk()` obtains a NUL-terminated string via `seq_buf_str()` and prints it line by line. `seq_buf_path()` reserves writable buffer space through `seq_buf_get_buf()`, lets `d_path()` format backward into it, mangles escapes, then commits either the byte count or an error. `seq_buf_hex_dump()` formats one row at a time via `hex_dump_to_buffer()` and appends with `seq_buf_printf()`.

## Dependencies
The file depends on `linux/seq_buf.h`, `linux/seq_file.h`, printk, string/printf helpers, path formatting, hex helpers, and `copy_to_user()`. `CONFIG_BINARY_PRINTF` gates binary printf support.

## Integration Points
Tracing, debug, and diagnostics code can construct messages in a `seq_buf` and later emit them to printk, seq_file, or user buffers. The APIs are exported mostly as GPL symbols for in-kernel consumers.

## Risks
The code relies on `s->size != 0`; writers warn on zero-size buffers but still use common overflow semantics. `seq_buf_puts()` requires space for a trailing NUL but does not count it in `len`, which is correct but easy to misuse when comparing capacities. `seq_buf_to_user()` returns `-EBUSY` when the requested start is at or beyond used length, so callers must distinguish EOF-like behavior from hard faults.

## Test/Build Signals
Build coverage should exercise `CONFIG_BINARY_PRINTF` and path-formatting availability. Runtime tests should cover exact-fit writes, overflow, multi-line printk output, hex dump rows with different prefix types, and partial user copies. The file has no local selftest in this subset.
