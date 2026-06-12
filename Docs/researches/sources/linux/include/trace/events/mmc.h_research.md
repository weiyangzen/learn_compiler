# Research: sources/linux/include/trace/events/mmc.h

## Purpose
`mmc.h` defines MMC request tracepoints for request start and completion.

## Important APIs/data structures
- `TRACE_SYSTEM` is `mmc`.
- Trace events: `mmc_request_start`, `mmc_request_done`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events capture command/stop/SBC opcodes, args, flags, retries, block size/count, data flags, tag, bytes transferred, error fields, and host/card names.

## Control flow
MMC core emits request_start before sending a request to the host and request_done after command/data/stop completion.

## Dependencies
- Direct includes: `linux/blkdev.h`, `linux/mmc/core.h`, `linux/mmc/host.h`, `linux/tracepoint.h`, `trace/define_trace.h`
- Includes `linux/blkdev.h`, `linux/mmc/core.h`, `linux/mmc/host.h`, and `linux/tracepoint.h`.

## Integration points
Supports eMMC/SD/SDIO diagnostics by correlating block requests with MMC command-level results.

## Risks
Command/error fields require MMC protocol knowledge; request traces can be frequent on storage workloads.

## Test/build signals
Build validates MMC tracepoint call sites; runtime signal is `events/mmc/*` during card IO or command failures.
