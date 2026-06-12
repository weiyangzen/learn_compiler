# Research: sources/linux/drivers/net/ethernet/freescale/dpaa/dpaa_eth_trace.h

## Purpose
This header defines DPAA Ethernet tracepoints for QMan frame descriptors on TX, RX, and TX confirmation paths.

## Important APIs/Data Structures
- `TRACE_SYSTEM dpaa_eth` names the trace subsystem.
- `DECLARE_EVENT_CLASS(dpaa_eth_fd)` captures netdev name, FQID, FD address, FD format, offset, length, and status.
- `DEFINE_EVENT()` instantiates `dpaa_tx_fd`, `dpaa_rx_fd`, and `dpaa_tx_conf_fd`.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` point trace generation at the local header.

## Control Flow
The header is included with `CREATE_TRACE_POINTS` in `dpaa_eth.c` to instantiate tracepoint storage and included normally elsewhere as needed. At runtime, calls such as `trace_dpaa_tx_fd()`, `trace_dpaa_rx_fd()`, and `trace_dpaa_tx_conf_fd()` record descriptor state when tracing is enabled.

## Dependencies
It depends on tracepoint infrastructure, `struct net_device`, QMan frame queue and frame descriptor helpers, and `dpaa_eth.h`.

## Integration Points
`dpaa_eth.c` emits these tracepoints on enqueue, receive, and confirmation paths. Users consume them through kernel tracing facilities under the `dpaa_eth` event system.

## Risks
- Tracepoint field extraction assumes the frame descriptor and FQ pointers are valid at call time.
- Include path settings must match the Makefile `CFLAGS_dpaa_eth.o` local include path.
- Changing QMan descriptor APIs requires synchronized updates to trace extraction helpers.

## Test/Build Signals
Build signals include successful trace event generation without duplicate `CREATE_TRACE_POINTS` definitions. Runtime signals are visible events named `dpaa_tx_fd`, `dpaa_rx_fd`, and `dpaa_tx_conf_fd` with sensible FQID and descriptor fields when tracing is enabled.
