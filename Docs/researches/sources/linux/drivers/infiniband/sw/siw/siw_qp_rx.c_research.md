# Research: sources/linux/drivers/infiniband/sw/siw/siw_qp_rx.c

## Purpose
`siw_qp_rx.c` implements the receive side of the SIW iWARP data path. It consumes TCP sk_buffs, parses MPA/DDP/RDMAP FPDUs, verifies protocol sequencing and CRC, places inbound SEND/WRITE/READ_RESPONSE data into registered memory, generates READ_RESPONSE work for inbound READ requests, handles TERMINATE messages, completes WQEs, and drops connections on protocol or access errors.

## Important APIs/Data Structures
- `siw_tcp_rx_data()` is the main `tcp_read_sock()` callback and advances the RX stream through header, data, and trailer states.
- Payload placement helpers include `siw_rx_umem()`, `siw_rx_kva()`, `siw_rx_pbl()`, and `siw_rx_data()`.
- Header validators `siw_send_check_ntoh()`, `siw_write_check_ntoh()`, and `siw_rresp_check_ntoh()` enforce DDP MSN/MO/QN, STag, target offset, and expected length rules.
- Opcode handlers `siw_proc_send()`, `siw_proc_write()`, `siw_proc_rreq()`, `siw_proc_rresp()`, and `siw_proc_terminate()` are referenced by `iwarp_pktinfo[]`.
- `siw_rqe_get()` consumes QP RQ or SRQ entries and prepares an active receive WQE.
- `siw_init_rresp()` transforms an inbound RDMA READ request into a TX READ_RESPONSE WQE or IRQ entry.
- `siw_rdmap_complete()` finalizes complete RDMAP messages, posts completions, invalidates STags, releases memory references, and advances ORQ/IRQ state.

## Control Flow
`siw_tcp_rx_data()` initializes the stream with the current skb segment, then loops while bytes remain. In `SIW_GET_HDR`, `siw_get_hdr()` copies enough DDP/RDMAP header bytes, validates protocol versions/opcode, selects tagged or untagged FPDU context, starts CRC, detects illegal message intersection, and computes data/trailer sizes. In data states, the opcode-specific handler validates headers and copies available payload into memory, returning `-EAGAIN` for partial FPDUs. In trailer state, `siw_get_trailer()` consumes padding and CRC, then `siw_rdmap_complete()` runs when the DDP last flag ends an RDMAP message.

SEND consumes an RQ/SRQ entry and copies payload across SGEs. WRITE resolves the remote STag and writes directly to target memory. READ request validates no inbound data and queues a READ_RESPONSE. READ response matches the current ORQ entry and completes the original read when all fragments arrive. Errors initialize TERMINATE where appropriate, report QP/CQ/SRQ events, and call `siw_qp_cm_drop()` to close the connection.

## Dependencies
The file depends on Linux skbuff copy and CRC support, highmem page mapping, RDMA verbs/SRQ semantics, SIW memory validation from `siw_mem.c`, QP completion and event helpers from `siw_qp.c`/`siw_verbs.c`, and protocol layouts/constants from `iwarp.h`.

## Integration Points
`siw_qp.c` socket callbacks call `tcp_read_sock()` with `siw_tcp_rx_data()`. `iwarp_pktinfo[]` in `siw_qp.c` routes opcodes to this file's handlers. `siw_qp_tx.c` sends READ_RESPONSE work produced here. `siw_mem.c` provides STag lookup and memory access checks. CM uses a special first-frame callback during MPA v2 peer-to-peer establishment that also reaches this RX path.

## Risks
RX state is reentrant across partial sk_buffs and FPDUs; any incorrect `fpdu_part_rem`, `skb_offset`, or `first_ddp_seg` update can corrupt protocol parsing. User memory CRC is computed from the skb rather than mutable target memory, which is correct but inefficient. Tagged and untagged streams may interleave, but same-type message intersection is fatal and must select the right context for error completion. SRQ limit events and RQ recycling require careful locking. Error paths must both complete or release active WQEs and avoid double-consuming ORQ entries.

## Test/Build Signals
Build signals include matching skbuff, highmem, and RDMA APIs. Runtime signals include segmented TCP receive, multi-FPDU SEND/WRITE/READ_RESPONSE, zero-length operations, CRC pass/fail, invalid MSN/MO/QN/STag/bounds errors, SRQ limit events, SEND_WITH_INV invalidation, inbound READ request response generation, peer TERMINATE handling, and connection drop after protocol violations.
