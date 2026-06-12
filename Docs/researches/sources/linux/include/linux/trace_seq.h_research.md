# Research: sources/linux/include/linux/trace_seq.h

## Purpose
This header defines `struct trace_seq`, the bounded formatting buffer used by tracing output paths before data is printed to seq_file or copied to userspace.

## Important APIs/data structures
- `struct trace_seq` wraps `struct seq_buf`, a `full` overflow flag, and a fixed page-sized buffer.
- Inline helpers initialize the buffer, query used bytes, get the current write pointer, detect overflow, and pop bytes.
- Formatting APIs include `trace_seq_printf()`, `trace_seq_vprintf()`, `trace_seq_bprintf()`, `trace_seq_puts()`, `trace_seq_putc()`, `trace_seq_putmem()`, hex dump helpers, bitmask helpers, path formatting, `trace_print_seq()`, `trace_seq_to_user()`, and `trace_seq_acquire()`.

## Control flow
Trace formatters initialize a `trace_seq`, append formatted fields or raw memory, check for overflow, and finally print or copy the accumulated buffer. When tracing is disabled, most helpers are inline no-ops or return failure indicators.

## Dependencies
The header includes `linux/seq_buf.h` and `asm/page.h`, and it depends on `CONFIG_TRACING` for real formatter declarations.

## Integration points
It is used by trace-event printers, trace iterators, remote event printers, tracefs seq_file output, and user-copy paths for trace data.

## Risks
The buffer is fixed size, so formatters must respect overflow state. Acquired raw space must be filled carefully. Stub builds can silently drop output unless callers handle return values.

## Test/build signals
Signals include formatter build coverage with and without tracing, correct overflow behavior, valid seq_file output, correct userspace copy lengths, and successful formatting of paths, masks, binary printk data, and hex dumps.
