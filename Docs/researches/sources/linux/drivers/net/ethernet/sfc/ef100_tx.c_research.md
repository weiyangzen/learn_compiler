# Research: sources/linux/drivers/net/ethernet/sfc/ef100_tx.c

## Purpose
Implements EF100 transmit queue allocation, initialization, descriptor construction, TSOv3 handling, representor TX prefix descriptors, TX doorbells, and TX completion processing.

## Important APIs/Data Structures
- `ef100_tx_probe()` allocates EF100 TX descriptor memory with an extra completion status descriptor.
- `ef100_tx_init()` binds a TX queue to the core netdev TX queue and initializes MCDI TX state.
- `ef100_enqueue_skb()` and `__ef100_enqueue_skb()` enqueue normal and representor SKBs.
- `ef100_tx_write()` posts already inserted buffers to hardware.
- `ef100_ev_tx()` maps TX completion events to `efx_xmit_done()`.
- Internal descriptor builders create SEND, SEG, TSO, VLAN, checksum, and representor prefix descriptors.

## Control Flow
Enqueue checks queue availability, decides whether GSO should use EF100 TSOv3 or fallback, reserves an EFV option buffer for representor traffic, DMA maps SKB data, builds descriptors, applies queue stop/wake accounting, and rings the doorbell depending on BQL, `xmit_more`, representor traffic, or pending descriptor limits. Descriptor construction emits a prefix descriptor for representor egress mports, a TSO descriptor for segmented TCP, or a SEND descriptor followed by SEG descriptors. Completion events report a descriptor count and queue label, from which the done index is computed.

## Dependencies
- Common TX helpers from `tx_common.h`, NIC helpers from `nic_common.h`, MCDI queue init from `mcdi_functions.h`, and MMIO helpers from `io.h`.
- EF100 register fields from `ef100_regs.h`.
- SKB checksum/GSO helpers, including IPv6 checksum support through `<net/ip6_checksum.h>`.

## Integration Points
- Used by EF100 netdev transmit paths through declarations in `ef100_tx.h`.
- Shares queue accounting with common `efx_tx_map_data()`, `efx_enqueue_unwind()`, BQL, and `efx_xmit_done()`.
- Representor TX passes `struct efx_rep` so the prefix descriptor can steer traffic to the representor mport.
- Doorbells use EF100 `ER_GZ_TX_RING_DOORBELL` indexed by hardware queue number.

## Risks
- TSOv3 descriptor fields modify TCP checksum state and depend on exact SKB header offsets, encapsulation flags, MSS limits, and NIC capability limits.
- Representor traffic intentionally avoids stopping the PF queue; incorrect fill-level checks could starve PF traffic or drop representor packets unnecessarily.
- Descriptor visibility relies on `wmb()` and `smp_mb()` before hardware fetch and completion races.
- `xmit_more` batching must still push before the 256-descriptor threshold.

## Test/Build Signals
- Compile coverage checks EF100 descriptor field names and TX helper signatures.
- Runtime signals include normal TX, TSO and encapsulated TSO, VLAN insertion, checksum offload, representor TX, BQL behavior, and TX completion progress.
- Counters such as `tso_fallbacks`, `tso_bursts`, `tx_packets`, and queue stop/wake behavior indicate whether paths are functioning.
