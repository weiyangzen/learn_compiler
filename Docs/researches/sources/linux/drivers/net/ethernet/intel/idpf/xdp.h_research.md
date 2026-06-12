# Research: sources/linux/drivers/net/ethernet/intel/idpf/xdp.h

## Purpose
`xdp.h` declares the IDPF XDP interface and provides inline descriptor production, TX finalization, and RX descriptor extraction helpers used by the XDP implementation and datapath code.

## Important APIs/data structures
- Public prototypes cover RX queue XDP info init/deinit, program propagation, XDPSQ acquire/release, XDPSQ polling, bulk TX flushing, feature setup, netdev BPF setup, and `ndo_xdp_xmit`.
- `idpf_xdp_tx_xmit()` fills one IDPF flex TX descriptor from a `libeth_xdp_tx_desc`, setting dtype, EOP, and optional checksum-enable command bits.
- `idpf_xdpsq_set_rs()`, `idpf_xdpsq_update_tail()`, and `idpf_xdp_tx_finalize()` set report-status, enforce DMA ordering, ring the tail, and queue cleanup timers.
- `struct idpf_xdp_rx_desc` is a qword-oriented view of `virtchnl2_rx_flex_desc_adv_nic_3`, with masks/accessors for buffer queue, generation, packet length, ptype, buffer ID, EOP, RSS hash, and timestamp fields.
- `idpf_xdp_get_qw0()` through `idpf_xdp_get_qw3()` copy or reconstruct descriptor qwords depending on `__LIBETH_WORD_ACCESS`.

## Control flow
The header's inline TX flow is: libeth prepares a bulk queue, `idpf_xdp_tx_xmit()` emits descriptors, `idpf_xdp_tx_finalize()` conditionally locks the queue, sets RS on the last produced descriptor, writes the tail register, queues the cleanup timer, and unlocks. RX metadata flow copies only the qwords needed by a caller and then uses `FIELD_GET()` accessors to decode hardware fields.

## Dependencies
The header includes `<net/libeth/xdp.h>` and `idpf_txrx.h`, and it uses IDPF descriptor command masks, Virtchnl2 advanced RX descriptor layout, endian conversion helpers, MMIO `writel_relaxed()`, DMA barriers, libeth XDPSQ locking/timer APIs, and static assertions.

## Integration points
`xdp.c` uses the declared APIs and inline descriptor helpers for XDP queue management and metadata. The RX descriptor view is tied directly to `virtchnl2_lan_desc.h` through the static size assertion, and metadata callbacks use the accessors to read ptype/hash/timestamp data. Queue setup and TX hot paths depend on the finalization helper to update hardware tail registers safely.

## Risks
The word-access and field-by-field descriptor reconstruction paths must remain equivalent. `idpf_xdp_tx_finalize()` has subtle conditions around `flush`, `sent`, and queue fullness; a missed RS or tail update can stall XDP TX completions. Descriptor command bit composition must match IDPF flex TX descriptor ABI. The RX descriptor static size assertion catches only size drift, not semantic bitfield drift.

## Test/build signals
Compile signals include the `static_assert()` against `virtchnl2_rx_flex_desc_adv_nic_3`, successful builds with and without `__LIBETH_WORD_ACCESS`, and matching prototypes with `xdp.c`. Runtime signals include valid XDP TX descriptor writes, tail updates reaching hardware, cleanup timers firing, correct RSS hash and timestamp metadata extraction, and no layout-related RX metadata corruption.
