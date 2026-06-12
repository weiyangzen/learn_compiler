# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-trace.h

## Purpose
This header defines DPAA2 Ethernet tracepoints for frame descriptors and raw buffer seeding on normal and AF_XDP paths.

## Important APIs/Data Structures
- `TRACE_SYSTEM dpaa2_eth` names the trace event subsystem.
- `DECLARE_EVENT_CLASS(dpaa2_eth_fd)` captures netdev name, DPAA2 FD address, length, and offset.
- FD events include `dpaa2_tx_fd`, `dpaa2_tx_xsk_fd`, `dpaa2_rx_fd`, `dpaa2_rx_xsk_fd`, and `dpaa2_tx_conf_fd`.
- `DECLARE_EVENT_CLASS(dpaa2_eth_buf)` captures virtual address, buffer size, DMA address, DMA map size, BPID, and netdev name.
- Buffer events include `dpaa2_eth_buf_seed` and `dpaa2_xsk_buf_seed`.

## Control Flow
The header is included by DPAA2 Ethernet code to declare trace helpers, and by one C file with `CREATE_TRACE_POINTS` to instantiate them. Runtime trace calls snapshot frame descriptor or buffer metadata when the corresponding event is enabled.

## Dependencies
It depends on tracepoint infrastructure, `struct net_device`, `struct dpaa2_fd` accessors, DMA address types, and local include path settings for trace generation.

## Integration Points
Core DPAA2 Ethernet and XSK paths emit these events around TX, RX, TX confirmation, and buffer seeding. Users consume them through ftrace/perf trace event tooling under `dpaa2_eth`.

## Risks
- The trace header references `struct dpaa2_fd` without including the full DPAA2 header here, so include ordering in C files must provide the type and accessors.
- Trace output omits FD status/format, so deeper error debugging may require companion instrumentation.
- Local trace include path must match the Makefile's `CFLAGS_dpaa2-eth.o`.

## Test/Build Signals
Build signals include successful tracepoint generation without duplicate definitions. Runtime signals are visible `dpaa2_eth` trace events for normal and XSK frame/buffer paths with plausible addresses, lengths, offsets, and BPIDs.
