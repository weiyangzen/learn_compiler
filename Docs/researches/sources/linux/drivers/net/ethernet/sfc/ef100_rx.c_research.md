# Research: sources/linux/drivers/net/ethernet/sfc/ef100_rx.c

## Purpose
Implements EF100 receive event handling, RX descriptor doorbells, RX prefix parsing, checksum extraction, error accounting, and representor delivery decisions for the SFC EF100 datapath.

## Important APIs/Data Structures
- `ef100_rx_buf_hash_valid()` reports the RSS hash-valid bit from an EF100 RX prefix.
- `efx_ef100_ev_rx()` consumes EF100 RX completion events and advances `removed_count`.
- `__ef100_rx_packet()` converts a completed RX buffer into either a PF GRO packet, a representor packet copy, or a dropped/error buffer.
- `ef100_rx_write()` fills EF100 RX descriptors and rings `ER_GZ_RX_RING_DOORBELL`.
- RX prefix helper macros decode `ESF_GZ_RX_PREFIX_*` fields.

## Control Flow
RX events provide a packet count. For each packet, `ef100_rx_packet()` syncs the DMA buffer, moves past the prefix, recycles pages, flushes any previous packet, and records the current buffer index. `__ef100_rx_packet()` then reads the prefix, handles raw-channel callbacks, drops FCS/short packets unless RXALL permits them, routes non-base ingress mports to VF representors when configured, derives checksum status, updates RX counters, and passes the packet to GRO. Descriptor posting loops from `notified_count` to `added_count`, writes DMA addresses into the ring, issues a memory barrier, writes the doorbell, and schedules credit grant work when needed.

## Dependencies
- Local RX/core helpers from `rx_common.h`, `efx.h`, `nic_common.h`, `ef100_nic.h`, and `io.h`.
- EF100 register field definitions from `ef100_regs.h`.
- MCDI and representor paths are visible through `mcdi_functions.h` and `CONFIG_SFC_SRIOV` guarded calls.

## Integration Points
- Called by EF100 event processing through `efx_ef100_ev_rx()`.
- Feeds common RX GRO via `efx_rx_packet_gro()` and buffer management via `efx_free_rx_buffers()` and `efx_recycle_rx_pages()`.
- Integrates EF100 MAE representors through `efx_ef100_find_rep_by_mport()` and `efx_ef100_rep_rx_packet()`.
- Uses NIC data fields such as `have_mport` and `base_mport` to distinguish PF traffic from representor traffic.

## Risks
- Prefix field decoding is tightly coupled to hardware layout; wrong lengths or offsets can corrupt checksum, mport, or packet length interpretation.
- Representor delivery copies the packet and then frees the PF buffer, so ownership assumptions must stay aligned with representor RX implementation.
- Doorbell ordering depends on `wmb()` and `notified_count`; missing ordering could expose incomplete descriptors to hardware.
- RX prefix pointer arithmetic assumes the buffer VA points immediately after the EF100 prefix.

## Test/Build Signals
- Compile coverage requires EF100 register names and RX helpers to remain synchronized.
- Runtime signals include RX CRC/truncation counters, `n_rx_merge_events`, `n_rx_mport_bad`, GRO delivery, and representor RX behavior.
- SR-IOV representor branches only build when `CONFIG_SFC_SRIOV` is enabled.
