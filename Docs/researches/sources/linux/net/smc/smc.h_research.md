# Research: sources/linux/net/smc/smc.h

## Purpose

`smc.h` is the main socket-facing SMC header. It defines protocol constants, socket states, CDC flag and cursor formats in host byte order, the core `struct smc_connection` and `struct smc_sock` fields used by the AF_SMC implementation, callback helpers for the internal CLC socket, byte-order helpers, and public function prototypes shared across the SMC socket, close, CLC, CDC, TX, and RX code.

## Important APIs/data structures

- Protocol and version constants include `SMC_V1`, `SMC_V2`, `SMC_RELEASE`, `SMCPROTO_SMC`, `SMCPROTO_SMC6`, and the default autocorking size.
- `enum smc_state` defines the socket state machine used by `af_smc.c`, `smc_close.c`, and CDC receive handling. It includes active/listen/init/closed states plus normal and abnormal close states.
- `struct smc_wr_rx_hdr` is the common LLC/CDC receive prefix used to demultiplex work-request payloads.
- `struct smc_cdc_conn_state_flags` and `struct smc_cdc_producer_flags` define protocol bitfields for close, abort, send-done, flow-control, urgent data, cursor-update request, and failover validation flags.
- `union smc_host_cursor` is the host-byte-order cursor representation for RMB/send-buffer producer and consumer positions. It supports atomic 64-bit access when available and is aligned to 8 bytes.
- `struct smc_host_cdc_msg` is the host-byte-order staging form for CDC messages.
- `struct smc_connection` holds per-connection transport state: link group, selected link, alert token, peer RMB data, send/RMB buffer descriptors, local and remote CDC control blocks, TX/RX cursors, buffer counters, locks, wait queues, urgent-data state, work items, and close/abort state.
- `struct smc_sock` embeds `struct sock` and ties it to the CLC TCP socket, connection state, listen/accept workers, fallback state, saved CLC callbacks, and locking for CLC release.
- Inline helpers `smc_clcsock_user_data*()`, `smc_clcsock_replace_cb()`, and `smc_clcsock_restore_cb()` manage callback owner lookup and safe callback swapping.

## Control flow

This header does not implement a full control flow, but it codifies the shared state transitions used elsewhere. Sockets begin as `SMC_INIT`, move to `SMC_LISTEN` for server sockets or `SMC_ACTIVE` after a completed CLC/RDMA/ISM handshake, and then pass through close-specific states as CDC close flags are sent or received. `struct smc_connection` is the object that CDC, TX, RX, close, and link-group code update to move data and signal remote state.

The cursor and CDC fields define how data flow is tracked: local TX control carries producer and consumer cursors to be sent to the peer; local RX control reflects the peer's last CDC message. Atomic counters such as `sndbuf_space`, `peer_rmbe_space`, and `bytes_to_rcv` expose flow-control and readiness state to send/receive/poll code.

CLC callback helpers are used when AF_SMC needs to replace TCP socket callbacks during listen or fallback. They save the original callback once, replace it with an SMC wrapper, and restore it during release or fallback cleanup.

## Dependencies

`smc.h` includes Linux socket, sock, genetlink, and type headers plus `smc_ib.h`, so it is visible to both generic socket code and SMC-R-specific code. It declares external protocol objects, hash tables, workqueues, the local system ID, socket operations from `af_smc.c`, and helper APIs consumed by other files in this subset.

## Integration points

- `af_smc.c` owns most prototypes declared here and initializes `struct smc_sock`.
- `smc_cdc.c` reads and updates `struct smc_connection` CDC cursors, state flags, work items, and counters.
- `smc_close.c` uses `enum smc_state`, CDC close flags, and connection work items for close state transitions.
- `smc_clc.c` uses version constants, `local_systemid`, and socket/connection structures during negotiation.
- TX/RX code outside this subset uses cursor, buffer, urgent-data, and wakeup fields defined here.

## Risks

- Bitfield layouts depend on endian-specific definitions; protocol compatibility relies on these matching wire format assumptions.
- `union smc_host_cursor` overlays structured cursor fields with atomic storage. Incorrect alignment or non-atomic fallback locking can corrupt cursor comparisons.
- `struct smc_connection` is shared by socket lock, bottom-half, tasklet, workqueue, and RDMA/ISM completion contexts; fields require the lock discipline implied by implementation files.
- State values are not TCP state values, but many socket operations map them to TCP-like semantics. Adding states or changing values can break poll, shutdown, close, and release logic.
- Callback replacement helpers intentionally save only once; nested or unbalanced replacements would restore the wrong callback or leave SMC callbacks installed on a TCP socket.

## Test/build signals

- Build signals include successful compilation on big-endian and little-endian bitfield targets, with and without native `atomic64_t`.
- Runtime signals include correct connect/listen/close state transitions, stable cursor arithmetic under concurrent TX/RX, and no callback leaks after fallback or release.
- Static assertions and compiler layout warnings around aligned/packed CDC structures should be treated as high-signal because these structures cross wire/device boundaries.
