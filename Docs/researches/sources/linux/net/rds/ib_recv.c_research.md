# Research: sources/linux/net/rds/ib_recv.c

## Purpose
`ib_recv.c` implements the RDS/IB receive path: receive work-request initialization, buffer refill, incoming-fragment assembly, ACK and credit update generation, congestion bitmap processing, and receive completion handling.

## Important APIs/Data Structures
Primary APIs include `rds_ib_recv_init_ring`, `rds_ib_recv_alloc_caches`, `rds_ib_recv_free_caches`, `rds_ib_recv_refill`, `rds_ib_inc_copy_to_user`, `rds_ib_recv_init_ack`, `rds_ib_set_ack`, `rds_ib_attempt_ack`, `rds_ib_ack_send_complete`, `rds_ib_piggyb_ack`, `rds_ib_recv_cqe_handler`, `rds_ib_recv_path`, `rds_ib_recv_init`, and `rds_ib_recv_exit`. Important structures are `struct rds_ib_recv_work`, `struct rds_ib_incoming`, `struct rds_page_frag`, `struct rds_ib_refill_cache`, and `struct rds_ib_ack_state`.

## Control Flow
Initialization seeds each receive WR with a header SGE and payload SGE. Refill acquires the `RDS_RECV_REFILL` bit, allocates ring slots, pulls or allocates an incoming object plus page fragment, maps the fragment for DMA, posts receives, and advertises credits when flow control is active. Completion unmaps the oldest posted fragment, validates the RDS header checksum, consumes ACK and credit fields, handles ACK-only frames, reassembles fragments into `ic->i_ibinc`, and calls `rds_recv_incoming` when a message completes. ACK state is updated from receive completions and sent either as an ACK-only WR or piggybacked on outgoing data.

## Dependencies
This file includes `rds_single_path.h`, `rds.h`, and `ib.h`. It depends on IB verbs posting and DMA APIs, `rds_ib_ring_*` from `ib_ring.c`, `rds_page_remainder_alloc` from `page.c`, message checksum helpers from `message.c`/`rds.h`, and receive delivery from `recv.c`.

## Integration Points
`ib_send.c` calls `rds_ib_piggyb_ack` and `rds_ib_ack_send_complete` handles special ACK WR completions. `recv.c` receives fully assembled messages through `rds_recv_incoming`. Congestion updates are passed to core congestion map code. Transport setup calls the slab init/exit functions and per-connection cache allocation/free routines.

## Risks
The refill cache uses per-CPU list heads with lockless transfer lists, so list corruption or missed cache transfer can leak incoming objects/frags. Completion assumes ordered receive completions and uses ring oldest rather than `wr_id`. Fragment header mismatch and checksum errors force reconnects. ACK logic must avoid losing `IB_ACK_REQUESTED` while one ACK WR is in flight, especially on platforms without atomic64.

## Test/Build Signals
Build coverage requires IB verbs, DMA mapping, and RDS IB structures from `ib.h`. Runtime signals include `s_ib_rx_ring_empty`, `s_ib_rx_refill_from_cq`, `s_ib_ack_sent`, `s_ib_ack_send_failure`, allocation-limit warnings, checksum drop counters, and successful slab teardown with `rds_ib_allocation` back to zero.
