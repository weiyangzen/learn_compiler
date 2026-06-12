# Research: sources/linux/drivers/net/ethernet/intel/idpf/xdp.c

## Purpose
`xdp.c` implements IDPF XDP support for split-queue vports. It registers RX queues with the XDP core, attaches page-pool or XSK memory models, propagates BPF programs to RX queues, prepares and tears down XDP TX queues, completes XDP TX through completion queues, implements `ndo_xdp_xmit`, exposes XDP metadata operations, and handles `netdev_bpf` setup commands.

## Important APIs/data structures
- `idpf_rxq_for_each()` abstracts iteration over RX queues across split and single queue resources.
- `idpf_xdp_rxq_info_init*()` and `idpf_xdp_rxq_info_deinit*()` manage `xdp_rxq_info` registration, memory model, page pool attachment, and splitQ XDPSQ links.
- `idpf_xdpsqs_get()` and `idpf_xdpsqs_put()` convert a suffix of TX queues into XDP TX queues with libeth locks/timers and `NOIRQ`/`XDP` flags.
- `idpf_xdpsq_poll()`, `idpf_xdpsq_complete()`, and `idpf_xdp_tx_prep()` drive XDP TX completion and free-space calculation.
- `idpf_xdp_xmit()` implements netdev XDP transmit using libeth bulk helpers.
- `idpf_xdpmo_rx_hash()` and `idpf_xdpmo_rx_timestamp()` implement XDP metadata callbacks for RSS hash and RX timestamp.
- `idpf_xdp()` handles `XDP_SETUP_PROG` and `XDP_SETUP_XSK_POOL`.

## Control flow
RX queue setup registers each RX queue with `__xdp_rxq_info_reg()`, associates either an XSK pool memory model or a page pool, and in split queue mode records the vport's XDP TX queue array and count in each RX queue. Program setup replaces per-queue RCU `xdp_prog` pointers when the vport is already up, stores the program in persistent user config, and triggers a soft queue-change reset when enabling or disabling XDP changes queue requirements.

When XDP TX queues are acquired, the code allocates one libeth timer per XDP TX queue, repurposes queues at `xdp_txq_offset`, clears flow scheduling, sets `NOIRQ` and `XDP` flags, binds completion queues, initializes thresholds, and prepares bulk TX support. TX completion parses 4-byte completion descriptors, tracks generation bits, completes XDP frames through libeth/page-pool helpers, updates `next_to_clean`, pending count, and XDP TX counters. `idpf_xdp_xmit()` verifies carrier/link state and delegates bulk transmit to libeth with IDPF descriptor production and finalize callbacks.

## Dependencies
The file depends on `idpf.h`, `idpf_ptp.h`, `idpf_virtchnl.h`, `xdp.h`, and `xsk.h`. It uses kernel BPF/XDP APIs, XSK setup, netdev BPF commands, RCU BPF program replacement, libeth XDP helpers, IDPF queue flags and queue models, PTP timestamp extension, and Virtchnl2 RX descriptor timestamp definitions.

## Integration points
XDP support integrates with vport queue allocation because enabling XDP may require reserved XDP TX queues and triggers `IDPF_SR_Q_CHANGE`. It integrates with AF_XDP through `XDP_SETUP_XSK_POOL` and XSK memory models, with PTP through XDP timestamp metadata, with RSS/ptype lookup through `rx_ptype_lkup`, and with queue/vector setup because XDP TX queues are marked `NOIRQ` and use completion queues differently from regular TX.

## Risks
The implementation only supports split TX queue model in `idpf_xdp()`, and many paths assume splitQ resources are valid. XDP program reference counts must be balanced across vport persistent state and per-RX-queue RCU pointers. XDP TX queue conversion changes queue flags, refill queue ownership, completion queue use, and timers; partial allocation failures must not leak timers. Completion parsing depends on generation-bit correctness and completion descriptor layout. Timestamp metadata relies on cached PHC time and valid descriptor timestamp bits.

## Test/build signals
Build signals include `CONFIG_BPF`, XDP, AF_XDP, libeth XDP helper availability, and PTP timestamp helper declarations. Runtime signals include successful `XDP_SETUP_PROG`, queue-change reset when needed, XDP redirect/transmit with carrier up, XDP TX completion freeing frames, AF_XDP pool setup on RX queues, `xdp_rxq_info` registration/unregistration without warnings, and metadata callbacks returning hash/timestamp only when descriptor data is valid.
