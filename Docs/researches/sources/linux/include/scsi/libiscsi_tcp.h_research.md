# Research: sources/linux/include/scsi/libiscsi_tcp.h

## Purpose
`libiscsi_tcp.h` defines the shared TCP data-path helper layer for iSCSI. It abstracts TCP stream segmentation, digest calculation, R2T queueing, receive parsing, and task transmit helpers for TCP-based iSCSI drivers.

## Important APIs/Data Structures
- `struct iscsi_segment` tracks linear or scatterlist payload progress, CRC pointers, padding, digest buffers, mapping state, and a completion callback.
- `struct iscsi_tcp_recv` stores the current incoming header, header buffer, parsed data length, and active segment.
- `struct iscsi_tcp_conn` binds the TCP receive context to an `iscsi_conn`, low-level private data, stop stage, and receive CRC state.
- `struct iscsi_tcp_task` tracks expected DataSN/R2TSN, current data offset, active R2T, R2T pool, and FIFO queue.
- Exported functions prepare header receive state, consume skbs, initialize/cleanup/transmit tasks, process segments, map scatterlists, compute header digests, allocate TCP connections, and manage R2T pools.

## Control Flow
The receive side prepares for a header with `iscsi_tcp_hdr_recv_prep()`, consumes skb bytes through `iscsi_tcp_recv_skb()`, advances `iscsi_segment` state, verifies digests when needed, and returns segment/skb/connection status. The transmit side initializes tasks with `iscsi_tcp_task_init()`, sends PDUs through `iscsi_tcp_task_xmit()`, and tracks solicited write data with the R2T FIFO and pool.

## Dependencies
This header builds on `libiscsi.h`, `sk_buff`, scatterlists, kfifo, and iSCSI protocol padding/digest definitions. Transport implementations provide socket I/O and optional CRC offload behavior.

## Integration Points
The TCP helpers integrate directly with `struct iscsi_conn` and `struct iscsi_task` from `libiscsi.h`. They are intended for software TCP iSCSI and related drivers that need common PDU framing while retaining driver-specific socket and offload code in `dd_data`.

## Risks
TCP stream parsing is sensitive to partial headers, padding, digest boundaries, and scatterlist mapping lifetime. R2T queue/pool locks must preserve ordering and avoid losing solicited write requests. Digest offload flags must match hardware behavior or data corruption can be accepted or valid traffic rejected.

## Test/Build Signals
Build coverage comes from TCP iSCSI transports. Runtime signals include successful login/text PDU exchange, large write handling with R2T, header/data digest validation, skb-fragmented receive streams, and task cleanup during connection recovery.
