# Research: sources/linux/drivers/ata/libata-trace.c

## Purpose
`libata-trace.c` provides string-formatting helpers used by libata trace events. Its job is not to control I/O, but to turn libata bitfields and subcommand encodings into readable trace payloads for ftrace/tracepoint consumers.

## Important APIs/Data Structures
- `libata_trace_parse_status()`: formats ATA status bits such as `ATA_BUSY`, `ATA_DRDY`, `ATA_DRQ`, and `ATA_ERR`.
- `libata_trace_parse_host_stat()`: formats BMDMA host status bits including `ATA_DMA_INTR`, `ATA_DMA_ERR`, and `ATA_DMA_ACTIVE`.
- `libata_trace_parse_eh_action()`: expands libata EH action flags like `ATA_EH_REVALIDATE`, `ATA_EH_SOFTRESET`, `ATA_EH_HARDRESET`, `ATA_EH_ENABLE_LINK`, and `ATA_EH_PARK`.
- `libata_trace_parse_eh_err_mask()`: formats completion/error masks such as `AC_ERR_TIMEOUT`, `AC_ERR_HSM`, `AC_ERR_HOST_BUS`, and `AC_ERR_NCQ`.
- `libata_trace_parse_qc_flags()` and `libata_trace_parse_tf_flags()`: decode QC and taskfile flags for tracing command lifecycle.
- `libata_trace_parse_subcmd()`: maps selected NCQ/ZAC subcommands to readable labels.
- All functions operate on `struct trace_seq` and return a pointer into the trace sequence buffer after appending a NUL terminator.

## Control Flow
- Each formatter captures the current buffer pointer with `trace_seq_buffer_ptr()`, appends a textual representation with `trace_seq_printf()` / `trace_seq_putc()`, terminates the string, and returns the original pointer for tracepoint use.
- Bitfield formatters follow the same pattern: print the raw numeric value when useful, then append a `{ ... }` clause listing set flags.
- `libata_trace_parse_subcmd()` switches first on the ATA command opcode, then on feature or HOB-sector subcommand fields to label selected composite commands such as `READ_LOG_DMA_EXT`, `DATASET_MANAGEMENT`, `REPORT_ZONES`, and zone-management out operations.

## Dependencies
- Includes `linux/kernel.h`, `linux/trace_seq.h`, and `trace/events/libata.h`.
- Depends on libata constants and enums being visible through the trace event headers and their included dependencies.
- Has no private state and no allocation or locking requirements.

## Integration Points
- Called by the trace event definitions in `trace/events/libata.h`, which are emitted throughout libata execution paths such as SFF/BMDMA command issue, completion, and error handling.
- Makes low-level events from files like `libata-sff.c` easier to interpret without duplicating formatting logic at each trace site.

## Risks
- The file must stay synchronized with libata flag definitions. If new flags or subcommands are added elsewhere and not reflected here, traces become incomplete or misleading.
- The EH action formatter contains overlapping reset checks; behavior is consistent enough for tracing, but future changes to reset flag combinations should verify the printed wording still matches intent.
- Because return values point into `trace_seq` internal storage, callers must continue following the normal tracepoint lifetime assumptions.

## Test/Build Signals
- Build coverage is primarily compile-time: trace formatters must match constants referenced by libata trace events.
- Runtime validation comes from inspecting libata trace output during command issue, DMA completion, EH, or zone-management activity and confirming readable labels appear instead of only raw hex.
- Good targeted checks include status decoding, host DMA status decoding, QC/taskfile flag formatting, and subcommand names for NCQ DSM and ZAC operations.
