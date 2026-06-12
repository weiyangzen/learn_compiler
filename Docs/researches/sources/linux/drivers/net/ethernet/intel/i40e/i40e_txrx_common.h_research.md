# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_txrx_common.h

## Purpose

`i40e_txrx_common.h` provides shared Tx/Rx helpers used by the normal i40e data path and companion paths such as AF_XDP. It declares common data-plane functions, defines XDP action result bits, builds Tx descriptor command qwords, updates Tx statistics, arms Tx writeback-on-ITR, detects programming-status Rx descriptors, and declares XSK ring cleanup/query hooks.

## Important APIs/Data Structures

- Declared shared functions include `i40e_xmit_xdp_tx_ring()`, `i40e_clean_programming_status()`, `i40e_process_skb_fields()`, `i40e_xdp_ring_update_tail()`, `i40e_update_rx_stats()`, `i40e_finalize_xdp_rx()`, and `i40e_release_rx_desc()`.
- XDP result bits are `I40E_XDP_PASS`, `I40E_XDP_CONSUMED`, `I40E_XDP_TX`, `I40E_XDP_REDIR`, and `I40E_XDP_EXIT`.
- `build_ctob()` constructs the second qword of a data Tx descriptor from command bits, header offset fields, buffer size, and L2 tag.
- `i40e_update_tx_stats()` updates per-ring packet/byte counters under `u64_stats_sync` and also accumulates totals in the q_vector Tx container.
- `WB_STRIDE` defines the four-descriptor writeback cadence used by writeback-on-ITR logic.
- `i40e_arm_wb()` decides when a Tx ring should request forced writeback on interrupt throttling for rings marked with `I40E_TXR_FLAGS_WB_ON_ITR`.
- `i40e_rx_is_programming_status()` identifies Flow Director or FCoE programming-status descriptors by checking the descriptor bit that shares position with SPH in packet descriptors.
- AF_XDP declarations include `i40e_xsk_clean_rx_ring()`, `i40e_xsk_clean_tx_ring()`, and `i40e_xsk_any_rx_ring_enabled()`.

## Control Flow

- Tx descriptor construction paths call `build_ctob()` for each data descriptor so the dtype, command, offset, size, and tag packing is centralized.
- Tx cleanup paths call `i40e_update_tx_stats()` after reclaiming completions; this keeps ring-level and vector-level counters synchronized for adaptive ITR.
- During Tx cleanup, `i40e_arm_wb()` checks pending hardware descriptors, NAPI budget, VSI state, and descriptor availability. If a small number of descriptors are waiting, it sets `tx_ring->arm_wb` so the NAPI poller can enable writeback-on-ITR.
- Rx polling paths call `i40e_rx_is_programming_status()` before interpreting a descriptor as a packet. When true, they dispatch to `i40e_clean_programming_status()` and recycle the backing buffer without building an SKB.
- XDP receive paths use the result bits to aggregate whether a batch needs redirect flushing or XDP Tx tail updates in `i40e_finalize_xdp_rx()`.

## Dependencies

- Includes `i40e.h`, which supplies `struct i40e_ring`, `struct i40e_vsi`, q_vector state, descriptor macros, flags, XSK helpers, and hardware state bits.
- Relies on descriptor bit definitions from the broader i40e headers, including Tx descriptor shifts and `I40E_RXD_QW1_LENGTH_SPH_MASK`.
- Uses kernel primitives such as `cpu_to_le64()`, `u64_stats_update_begin/end()`, `test_bit()`, and DMA/networking types.

## Integration Points

- This header is a compact bridge between `i40e_txrx.c` and `i40e_xsk.c`, allowing zero-copy AF_XDP paths to reuse normal XDP Tx, descriptor tail, Rx statistics, and programming-status handling contracts.
- `build_ctob()` integrates higher-level offload decisions from the Tx path with hardware descriptor layout from `i40e_type.h`.
- `i40e_update_tx_stats()` feeds the q_vector counters consumed by adaptive interrupt moderation.
- `i40e_arm_wb()` integrates Tx completion cleanup with interrupt programming in `i40e_napi_poll()` and writeback-on-ITR hardware support.
- Programming-status detection integrates Flow Director programming with normal Rx descriptor processing.

## Risks

- Incorrect bit packing in `build_ctob()` would corrupt every normal and XDP data descriptor emitted through the shared helper.
- `i40e_update_tx_stats()` updates both synchronized ring stats and unsynchronized q_vector accumulators; callers must use it in NAPI/cleanup contexts that match the existing concurrency assumptions.
- `i40e_arm_wb()` depends on accurate hardware pending counts and VSI state; bad conditions can either miss needed forced writebacks or generate unnecessary interrupts.
- `i40e_rx_is_programming_status()` intentionally reuses the SPH-position bit because packet split is unsupported. Enabling packet split without revisiting this helper would misclassify descriptors.
- XDP result bits are combined as a mask in the Rx path; adding values requires preserving the bitmask semantics.

## Test/Build Signals

- Build should verify that normal Tx/Rx and AF_XDP users agree on declared prototypes and visible ring fields.
- Descriptor-level tests or hardware traffic should validate that Tx packets with VLAN tags, checksum offload, TSO, and XDP_TX are emitted correctly through `build_ctob()`.
- Tx cleanup tests should show packet and byte counters increasing on both ring stats and q_vector Tx totals.
- Writeback-on-ITR behavior should be checked on capable hardware, especially X722-like paths where small pending Tx batches need forced writeback while NAPI remains active.
- Flow Director add/delete tests should confirm programming-status descriptors are recognized and not passed up as normal packets.
