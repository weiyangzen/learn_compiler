# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_xdp.c

## Purpose
`ena_xdp.c` implements ENA's XDP support: XDP TX mapping/submission, ndo XDP transmit, XDP queue setup/teardown, RX queue XDP metadata registration, program exchange, BPF attach/detach handling, and NAPI polling for XDP TX completion queues.

## Important APIs/data structures
The file uses `struct ena_ring` for both RX and dedicated XDP TX queues, `struct ena_tx_buffer` with `xdp_frame` storage, `struct ena_com_tx_ctx` for descriptor preparation, and `struct netdev_bpf` for BPF/XDP setup requests.

Important functions include `ena_xdp_xmit_frame()`, `ena_xdp_xmit()`, `ena_setup_and_create_all_xdp_queues()`, `ena_xdp_register_rxq_info()`, `ena_xdp_unregister_rxq_info()`, `ena_xdp_exchange_program_rx_in_range()`, `ena_xdp()`, and `ena_xdp_io_poll()`.

## Control flow
For XDP TX, `ena_xdp_xmit()` validates flags and device state, selects a dedicated XDP TX ring based on CPU, locks the ring, submits frames through `ena_xdp_xmit_frame()`, and doorbells on flush. Frame submission maps the frame data for DMA, handles LLQ push-header split if needed, fills `ena_com_tx_ctx`, calls common ENA TX submission, and unmaps/returns on errors.

Queue setup initializes XDP rings after the regular IO queues, allocates TX resources, and creates TX IO queues for XDP-only traffic. RX queue registration publishes XDP RX queue info and shared-page memory model. Program exchange updates adapter/ring BPF program pointers and adjusts RX headroom between `XDP_PACKET_HEADROOM` and `NET_SKB_PAD`.

The BPF setup path validates MTU and queue availability, creates/destroys XDP queues as needed, exchanges programs, and updates netdev XDP feature flags. XDP IO polling cleans XDP TX completions, returns completed frames, acknowledges completions, and unmasks interrupts.

## Dependencies
This file depends on `ena_xdp.h`, which includes ENA netdev state and Linux BPF/XDP tracing support. It calls common ENA functions from `ena_netdev.c` for TX submission, resource setup, queue creation, unmapping, interrupt unmasking, and invalid request id handling. It depends on DMA mapping APIs and kernel XDP APIs such as `xdp_rxq_info_reg()`, `xdp_return_frame()`, and `bpf_prog` reference handling.

## Integration points
`ena_netdev.c` wires `ena_xdp()` to `ndo_bpf` and `ena_xdp_xmit()` to `ndo_xdp_xmit`, calls XDP RX execution from the RX polling path through helpers in `ena_xdp.h`, and includes XDP queues in up/down/reset flows. Dedicated XDP TX rings are placed after normal IO queues using `xdp_first_ring` and `xdp_num_queues`.

## Risks
XDP requires twice the normal queue count because each RX queue needs a paired XDP TX queue; attaching XDP when insufficient queues exist must fail. XDP multi-buffer packets are not supported by the RX path, so oversized or fragmented RX packets are dropped under XDP. DMA ownership transitions between RX pages, XDP frames, and TX completion are delicate; forwarded frames must be unmapped from RX and returned only after TX completion or failed submission. CPU-based queue selection means multiple CPUs can share a ring, requiring `xdp_tx_lock`.

## Test/build signals
Build signal is successful ENA compilation with XDP/netdev BPF APIs. Runtime signals include XDP attach/detach, MTU limit enforcement, `XDP_PASS`, `XDP_DROP`, `XDP_TX`, and `XDP_REDIRECT` behavior, correct XDP stats, no invalid XDP request id resets, clean queue teardown on detach/reset, and successful `ndo_xdp_xmit` from redirect users.
