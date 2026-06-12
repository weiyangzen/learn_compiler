# Research: sources/linux/drivers/nvme/host/trace.c

## Purpose
This file provides helper formatters used by NVMe tracepoints. It decodes admin, NVM, zoned, reservation, and fabrics command-specific dwords into human-readable trace strings.

## Important APIs/data structures
The exported parser functions are `nvme_trace_parse_admin_cmd()`, `nvme_trace_parse_nvm_cmd()`, `nvme_trace_parse_fabrics_cmd()`, and `nvme_trace_disk_name()`. Internally, many small `nvme_trace_*()` helpers format command-specific fields from `cdw10` or fabrics-specific data. Static string tables decode zone management actions, zone report filters, and reservation types/actions.

## Control flow
Each tracepoint passes a `trace_seq`, opcode/fabrics type, and raw command bytes. The public parser switches on opcode and dispatches to a specialized formatter when available, otherwise falling back to a raw byte dump. Formatters take unaligned little-endian fields from command dwords, append formatted text to the trace sequence, NUL-terminate it with `trace_seq_putc(p, 0)`, and return the original buffer pointer.

## Dependencies
The file depends on `trace.h` for declarations and tracepoint context, `<linux/unaligned.h>` for safe unaligned command decoding, and NVMe opcode/constants from included NVMe headers via `trace.h`.

## Integration points
The parser functions are referenced by `trace.h` trace event print macros, especially `nvme_setup_cmd`. `nvme_trace_disk_name()` is used by trace print formatting to conditionally prefix disk names. The file also exports the `nvme_sq` tracepoint symbol for GPL modules.

## Risks
The parser assumes the trace event copied at least 24 command-specific bytes. Incorrect offsets or endian handling would produce misleading diagnostics rather than changing I/O behavior. New NVMe opcodes fall back to raw dumps unless added here, reducing readability. Trace sequence formatting must always NUL-terminate returned strings.

## Test/build signals
Build signals include successful compilation with tracepoints enabled and no missing NVMe opcode symbols. Runtime validation comes from enabling NVMe trace events and confirming decoded output for admin queue commands, read/write/write-zeroes/zone commands, reservations, and fabrics property/connect/auth commands.
