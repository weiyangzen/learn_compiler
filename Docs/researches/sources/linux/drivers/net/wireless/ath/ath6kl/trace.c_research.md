# Research: sources/linux/drivers/net/wireless/ath/ath6kl/trace.c

## Purpose
`trace.c` instantiates ath6kl tracepoints declared in `trace.h` and exports selected SDIO tracepoint symbols for use across ath6kl modules.

## Important APIs/Data Structures
- `CREATE_TRACE_POINTS` causes the tracepoint definitions in `trace.h` to emit storage rather than only declarations.
- `EXPORT_TRACEPOINT_SYMBOL(ath6kl_sdio)` exports the normal SDIO transfer tracepoint.
- `EXPORT_TRACEPOINT_SYMBOL(ath6kl_sdio_scat)` exports the SDIO scatter transfer tracepoint.

## Control Flow
The file has no runtime control flow. Its effect happens at build/link time: include `trace.h` once with `CREATE_TRACE_POINTS`, then export the tracepoint symbols so separately built ath6kl objects can call the generated `trace_ath6kl_*` helpers.

## Dependencies
It depends on Linux module support and the tracepoint machinery configured by `trace.h`. It must be compiled exactly once for the trace system to avoid duplicate tracepoint definitions.

## Integration Points
- `sdio.c` calls `trace_ath6kl_sdio()` and `trace_ath6kl_sdio_scat()`.
- WMI, HTC, and debug code can include `trace.h` for inline/generated trace helpers.
- Module builds rely on the exported SDIO tracepoints when SDIO support is split from common ath6kl objects.

## Risks
Including `CREATE_TRACE_POINTS` in more than one translation unit would duplicate symbols. Removing the exports can break modular SDIO builds that reference exported tracepoint symbols. The file itself is small, so most risk comes from tracepoint definition changes in `trace.h`.

## Test/Build Signals
Build signals include successful tracepoint symbol generation and no duplicate definition errors. Runtime signals include tracefs/perf visibility for ath6kl trace events when tracing is enabled. Failure signals include unresolved `__tracepoint_ath6kl_sdio` or `__tracepoint_ath6kl_sdio_scat` symbols in modular builds.
