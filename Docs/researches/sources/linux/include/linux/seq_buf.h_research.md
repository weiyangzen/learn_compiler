# Research: sources/linux/include/linux/seq_buf.h

## Purpose
This header defines `struct seq_buf`, a bounded string/data accumulation helper used by tracing and other code that needs sequential formatting into a caller-provided buffer.

## Important APIs/Data Structures
`struct seq_buf` stores `buffer`, `size`, and `len`. Macros and inline helpers include `DECLARE_SEQ_BUF()`, `seq_buf_clear()`, `seq_buf_init()`, `seq_buf_has_overflowed()`, `seq_buf_set_overflow()`, `seq_buf_buffer_left()`, `seq_buf_used()`, `seq_buf_str()`, `seq_buf_get_buf()`, `seq_buf_commit()`, and `seq_buf_pop()`. Declared output helpers include `seq_buf_printf()`, `seq_buf_vprintf()`, `seq_buf_puts()`, `seq_buf_putc()`, `seq_buf_putmem()`, `seq_buf_putmem_hex()`, `seq_buf_path()`, `seq_buf_hex_dump()`, `seq_buf_print_seq()`, `seq_buf_to_user()`, and `seq_buf_do_printk()`.

## Control Flow
Users initialize or declare a buffer, append formatted or raw data, and check overflow state. For custom writes, `seq_buf_get_buf()` returns a writable tail region and `seq_buf_commit()` advances `len` or marks overflow on negative commit. `seq_buf_str()` ensures a NUL terminator before string use.

## Dependencies
The header includes `linux/bug.h`, `linux/minmax.h`, `linux/seq_file.h`, and `linux/types.h`. Binary printf support is gated by `CONFIG_BINARY_PRINTF`.

## Integration Points
It integrates with trace formatting, printk emission, seq_file output via `seq_buf_print_seq()`, user copying, path rendering, and hex dump formatting.

## Risks
Overflow is represented by `len > size`, not by truncating `len` to the last valid byte. Callers must use the helper APIs rather than raw buffer operations. `seq_buf_commit()` asserts that positive commits fit, so overflow writers must pass a negative value.

## Test/Build Signals
Build signals include users with and without `CONFIG_BINARY_PRINTF`. Runtime signals include correct truncation/overflow detection, NUL termination, user-copy offsets, and hex/path formatting tests.
