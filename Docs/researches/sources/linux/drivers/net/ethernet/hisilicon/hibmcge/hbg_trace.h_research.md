# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_trace.h

## Purpose
Defines the HIBMCGE tracepoint for RX descriptor decoding.

## Important APIs/Data Structures
Defines `TRACE_SYSTEM hibmcge` and `TRACE_EVENT(hbg_rx_desc)`. The trace event records descriptor index, port number, packet length, valid size, IP offset, VLAN, parse mode, L3/L4/L2 error codes, PCI name, and netdev name.

## Control Flow
At compile time, the trace macro expands into tracepoint infrastructure. At runtime, `trace_hbg_rx_desc` is called from RX NAPI after descriptor synchronization and before packet validation.

## Dependencies
Depends on Linux tracepoint infrastructure, bitfield helpers, PCI name helpers, `hbg_reg.h` descriptor masks, and the local include path/file definitions required by `trace/define_trace.h`.

## Integration Points
Included with `CREATE_TRACE_POINTS` in `hbg_txrx.c`, making RX descriptor fields observable through ftrace/perf tooling.

## Risks
Trace fields must match `struct hbg_rx_desc` bit layout. Tracepoint overhead is normally disabled but can become relevant under heavy RX tracing. Include guard and `TRACE_INCLUDE_PATH` placement must stay compatible with kernel trace generation rules.

## Test/Build Signals
Build success of generated trace code and ability to enable `hibmcge:hbg_rx_desc` are the key signals.
