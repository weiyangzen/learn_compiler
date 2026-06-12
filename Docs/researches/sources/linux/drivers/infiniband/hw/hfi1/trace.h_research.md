# Research: sources/linux/drivers/infiniband/hw/hfi1/trace.h

## Purpose

`trace.h` is the umbrella trace include for HFI1. It defines a shared receive packet type symbolic printer and then includes the individual tracepoint declaration headers used by the driver.

## Important APIs/Data Structures

- `packettype_name(etype)` maps an `RHF_RCV_TYPE_*` constant to a printable symbolic name.
- `show_packettype(etype)` expands to `__print_symbolic()` for `EXPECTED`, `EAGER`, `IB`, `ERROR`, and `BYPASS` receive types.
- The file includes trace declaration headers for debug, miscellaneous, context, IB headers, RC, RX, TX, MMU, iowait, and TID tracing.

## Control Flow

This header has no runtime control flow of its own. Its role is preprocessor composition. Trace headers included after `show_packettype()` can use that shared macro in `TP_printk()` implementations. `trace.c` includes this file with `CREATE_TRACE_POINTS` defined so Linux tracepoint definitions are emitted from a single translation unit.

## Dependencies

- Depends on receive header flag constants such as `RHF_RCV_TYPE_EXPECTED`, `RHF_RCV_TYPE_EAGER`, `RHF_RCV_TYPE_IB`, `RHF_RCV_TYPE_ERROR`, and `RHF_RCV_TYPE_BYPASS`.
- Depends on Linux trace macro support through the included tracepoint headers.
- The included headers each set their own `TRACE_SYSTEM` and `TRACE_INCLUDE_FILE`.

## Integration Points

- `trace.c` includes this file to instantiate tracepoints and helper function prototypes.
- RX and IB header trace declarations use `show_packettype()` to format packet receive type fields.
- Driver code can include this umbrella instead of selecting individual trace headers when it needs multiple tracepoint families.

## Risks

- This file includes more trace families than some callers may need; include order and `TRACE_SYSTEM` resets must remain correct in the individual headers.
- Adding a receive type to hardware definitions without updating `show_packettype()` would leave traces with less useful symbolic output.
- Because trace headers use `define_trace.h`, this umbrella should be used carefully to avoid duplicate tracepoint instantiation outside the intended `trace.c` path.

## Test/Build Signals

- Build signals include successful tracepoint generation from `trace.c` and no duplicate symbol errors.
- Runtime signals include symbolic packet type strings in RX and IB header traces rather than raw numeric values for known receive types.
