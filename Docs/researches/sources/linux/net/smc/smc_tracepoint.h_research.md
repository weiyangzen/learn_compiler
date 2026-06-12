# Research: sources/linux/net/smc/smc_tracepoint.h

## Purpose

`smc_tracepoint.h` declares trace events for SMC fallback decisions, TX/RX message lengths, and SMC-R link-down diagnostics.

## Important APIs and Data Structures

- `TRACE_EVENT(smc_switch_to_fallback)` records SMC socket pointer, CLC socket pointer, network cookie, and fallback reason.
- `DECLARE_EVENT_CLASS(smc_msg_event)` defines common fields for message length events.
- `DEFINE_EVENT(... smc_tx_sendmsg)` and `DEFINE_EVENT(... smc_rx_recvmsg)` specialize the shared message event class.
- `TRACE_EVENT(smcr_link_down)` records link, link group, network cookie, link state, IB device name, and caller location.

## Control Flow

The header is declarative. When included normally, it provides trace call prototypes. When included through `smc_tracepoint.c` with `CREATE_TRACE_POINTS`, Linux tracing generates event descriptors and tracepoint storage.

## Dependencies

The file depends on Linux tracepoint macros, IPv6/TCP headers used by included SMC socket structures, and SMC core structures for socket, connection, link, and link-group fields.

## Integration Points

SMC fallback, send, receive, and link failure code call the generated `trace_smc_*()` helpers. The trace output connects kernel SMC activity to tracing tools and provides net namespace correlation through `net_cookie`.

## Risks

Tracepoint field expressions dereference SMC socket and link internals, so call sites must pass live objects. The message event extracts `smc->conn.lnk->ibname` only when a link exists; similar guards are needed for any future fields. Tracepoint ABI changes can affect external tracing scripts.

## Test and Build Signals

Build signals include successful trace header generation and no duplicate trace system definitions. Runtime validation should enable each event and verify fallback reasons, TX/RX lengths, device names, and link-down caller symbols are populated without crashes.
