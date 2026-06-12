# Research: sources/linux/kernel/trace/trace_seq.c

## Purpose
`trace_seq.c` implements trace-specific sequence-buffer helpers used by trace output code to build complete formatted records before emitting them to seq_file or userspace readers.

## Important APIs/Data Structures
- Public formatting APIs include `trace_seq_printf()`, `trace_seq_vprintf()`, `trace_seq_bprintf()`, `trace_seq_puts()`, `trace_seq_putc()`, `trace_seq_putmem()`, `trace_seq_putmem_hex()`, `trace_seq_bitmask()`, `trace_seq_bitmask_list()`, `trace_seq_path()`, `trace_seq_hex_dump()`, and `trace_seq_acquire()`.
- Output transfer APIs include `trace_print_seq()` for seq_file and `trace_seq_to_user()` for userspace reads.
- The implementation wraps `struct trace_seq`, its embedded `seq_buf`, `full` overflow flag, and `readpos`.

## Control Flow
All write helpers lazily initialize zeroed `trace_seq` objects, check the `full` flag, attempt a complete write through seq_buf helpers, and roll back the previous length on overflow. Simple put helpers pre-check available buffer space before committing. `trace_print_seq()` only resets the source buffer after successful seq_file transfer. `trace_seq_to_user()` copies from the current read position and advances it by the copied byte count.

## Dependencies
The file depends on `linux/trace_seq.h`, seq_file, seq_buf helpers, uaccess copy paths, path formatting, bitmask formatting, and hex dump formatting.

## Integration Points
Trace event printers, ftrace diagnostics, remote tracing, recursion reports, and many tracing subsystems use these helpers to avoid partial record writes. Several functions are exported to GPL modules or all modules.

## Risks
- Correct rollback on overflow is central: callers often assume a failed append leaves the previous sequence intact.
- `trace_seq_acquire()` only warns if insufficient space; callers must request valid lengths and fill the acquired memory correctly.
- `trace_seq_to_user()` returns `-EBUSY` when all data is consumed, and readers such as `trace_pipe` use that as a signal to refill the sequence.

## Test/Build Signals
Build failures indicate drift in `seq_buf` or `trace_seq` APIs. Runtime signals are clean trace output without truncated or interleaved records, and reader loops properly handling `-EBUSY` refills.
