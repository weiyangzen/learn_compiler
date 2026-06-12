# Research: sources/linux/arch/powerpc/platforms/powernv/vas-trace.h

## Purpose
This header defines the tracepoints used by the PowerNV VAS implementation to observe receive-window creation, send-window creation, and CRB paste operations.

## Important APIs/Data Structures
- `TRACE_EVENT(vas_rx_win_open, ...)`
- `TRACE_EVENT(vas_tx_win_open, ...)`
- `TRACE_EVENT(vas_paste_crb, ...)`
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` point trace generation back at this architecture-local header.

## Control Flow
There is no runtime control flow here beyond tracepoint expansion. The file is included by `vas-window.c` with `CREATE_TRACE_POINTS` defined so the tracepoint descriptors and call sites are generated in exactly one translation unit. Other users may include the header without generating definitions.

Each event captures arguments at the point where a window is opened or a paste is attempted. The receive-window event stores task PID, VAS id, coprocessor type, and local-notify identity. The send-window event records task PID, VAS id, coprocessor type, LPID, and PIDR. The paste event records PID, VAS id, window id, and the mapped paste address.

## Dependencies
- Generic kernel tracepoint infrastructure.
- `struct vas_rx_win_attr`, `struct vas_tx_win_attr`, and `struct pnv_vas_window` from the VAS ABI.
- Scheduler task structures for PID attribution.

## Integration Points
- `vas-window.c` calls `trace_vas_rx_win_open()`, `trace_vas_tx_win_open()`, and `trace_vas_paste_crb()`.
- User-space and kernel tracing tools can subscribe to the `vas` trace system for lifecycle and data-path visibility.

## Risks
- Tracepoint payloads mirror internal attributes closely, so future field renames or semantic changes in VAS structs must be reflected here.
- `vas_paste_crb` records the paste address, which is useful for diagnosis but exposes a low-level hardware mapping detail to tracers.

## Test/Build Signals
- The header guard pattern `!defined(_VAS_TRACE_H) || defined(TRACE_HEADER_MULTI_READ)` follows the standard trace-event contract.
- `TRACE_SYSTEM vas` identifies the trace namespace users should see.
- The file is only meaningful when `vas-window.c` is built and `CREATE_TRACE_POINTS` instantiates it.
