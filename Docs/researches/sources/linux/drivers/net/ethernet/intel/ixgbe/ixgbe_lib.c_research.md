# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_lib.c

## Purpose

This file implements ixgbe queue, ring, q_vector, and interrupt-scheme setup. It decides how many Rx, Tx, and XDP queues to allocate based on enabled features such as DCB, SR-IOV/VMDq, RSS, Flow Director, FCoE, and XDP; negotiates MSI-X or MSI/legacy interrupts; allocates q_vectors and ring structures; maps logical rings to hardware register indices; and provides the advanced Tx context descriptor writer.

## Important APIs/Data Structures

- Public lifecycle APIs are `ixgbe_init_interrupt_scheme()` and `ixgbe_clear_interrupt_scheme()`.
- Public descriptor API `ixgbe_tx_ctxtdesc()` writes an advanced Tx context descriptor at `tx_ring->next_to_use`.
- Queue-count selection helpers include `ixgbe_set_num_queues()`, DCB-specific `ixgbe_set_dcb_sriov_queues()` and `ixgbe_set_dcb_queues()`, SR-IOV-specific `ixgbe_set_sriov_queues()`, RSS fallback `ixgbe_set_rss_queues()`, and `ixgbe_xdp_queues()`.
- Ring register-index caching helpers include `ixgbe_cache_ring_register()`, DCB/SR-IOV variants, `ixgbe_cache_ring_sriov()`, and `ixgbe_cache_ring_rss()`.
- Interrupt helpers include `ixgbe_acquire_msix_vectors()`, `ixgbe_set_interrupt_capability()`, and `ixgbe_reset_interrupt_capability()`.
- q_vector helpers include `ixgbe_alloc_q_vector()`, `ixgbe_alloc_q_vectors()`, `ixgbe_free_q_vector()`, `ixgbe_free_q_vectors()`, and `ixgbe_add_ring()`.
- The code manipulates adapter-owned arrays and feature descriptors: `adapter->rx_ring`, `adapter->tx_ring`, `adapter->xdp_ring`, `adapter->q_vector`, `adapter->ring_feature[]`, queue counts, pool counts, traffic-class counts, interrupt flags, and MSI-X entries.

## Control Flow

- `ixgbe_init_interrupt_scheme()` first calls `ixgbe_set_num_queues()` to choose queue counts and feature masks. It then calls `ixgbe_set_interrupt_capability()` to prefer MSI-X and fall back to MSI or legacy, allocates q_vectors with `ixgbe_alloc_q_vectors()`, caches hardware register indices with `ixgbe_cache_ring_register()`, logs the final queue counts, and marks the adapter down.
- `ixgbe_set_num_queues()` initializes the base one-Rx/one-Tx state and then tries feature combinations from most constrained to least: DCB plus SR-IOV, DCB alone, SR-IOV/VMDq, then RSS.
- DCB paths divide queues across traffic classes and disable Flow Director ATR when incompatible. SR-IOV paths allocate VMDq pools, set RSS per pool where possible, disable ATR, and account for optional FCoE queue reservation. RSS fallback sets the RSS mask, optionally enables Flow Director hash capability when ATR sampling is configured, reserves optional FCoE queues, and adds XDP queues when an XDP program is present.
- `ixgbe_set_interrupt_capability()` attempts MSI-X first. If MSI-X allocation fails, it disables incompatible features such as multi-TC DCB, SR-IOV, and RSS, recalculates queue counts for a single q_vector, and then tries MSI before legacy fallback.
- `ixgbe_alloc_q_vectors()` distributes Rx, Tx, and XDP rings across q_vectors. It may allocate Rx-only vectors first when vectors are plentiful, then interleaves remaining rings across vectors. Each vector initializes NAPI, interrupt throttle settings, ring containers, ring counts, queue indices, and adapter array pointers.
- `ixgbe_cache_ring_register()` assigns hardware register indices after rings exist. It tries DCB/SR-IOV mappings first, then DCB, then SR-IOV/VMDq, then direct RSS indexing. FCoE queue ranges receive special handling when compiled in.
- `ixgbe_clear_interrupt_scheme()` zeros queue counts, frees q_vectors, and disables MSI-X or MSI resources.
- `ixgbe_tx_ctxtdesc()` consumes the next Tx context descriptor slot, advances `next_to_use` with wraparound, forces advanced context descriptor type bits, and writes all four descriptor dwords in little-endian form.

## Dependencies

- Includes `ixgbe.h` and `ixgbe_sriov.h`.
- Conditional DCB code is guarded by `CONFIG_IXGBE_DCB`; conditional FCoE code is guarded by `IXGBE_FCOE`; DCA state is guarded by `CONFIG_IXGBE_DCA`.
- Uses PCI interrupt APIs `pci_enable_msix_range()`, `pci_disable_msix()`, `pci_enable_msi()`, and `pci_disable_msi()`.
- Uses networking APIs such as `netdev_set_tc_queue()`, `netdev_set_num_tc()`, `netdev_reset_tc()`, and `netif_napi_add()`.
- Uses CPU/NUMA helpers such as `num_online_cpus()`, `nr_cpu_ids`, `cpumask_local_spread()`, `cpu_to_node()`, and `dev_to_node()`.
- Depends on ixgbe constants and helpers including queue limits, VMDq masks, RSS masks, `IXGBE_FLAG_*`, `ixgbe_disable_sriov()`, `ixgbe_fcoe_get_tc()`, `ixgbe_poll()`, ring state helpers, descriptor macros, and `FIELD_PREP()`.

## Integration Points

- Adapter open/probe paths call `ixgbe_init_interrupt_scheme()` before queue resources are used by Tx/Rx paths.
- Adapter close/remove or reconfiguration paths call `ixgbe_clear_interrupt_scheme()` to release NAPI, ring, and interrupt resources.
- SR-IOV control integrates through `ixgbe_disable_sriov()` when interrupt fallback cannot support virtualization.
- DCB configuration is reflected into netdev traffic-class queue mappings and may be reset when MSI-X is unavailable.
- FCoE support, when enabled, affects queue counts, offsets, register mappings, and Rx ring state.
- XDP support contributes dedicated XDP rings when `adapter->xdp_prog` is present.
- The Tx datapath uses `ixgbe_tx_ctxtdesc()` for context descriptors used by offloads such as segmentation, checksum, VLAN/MAC/IP length state, FCoE EOF/SA index, and IPsec-related fields.

## Risks

- Queue allocation and ring register mapping must stay in sync. A wrong feature mask, offset, or register index can bind a software ring to the wrong hardware queue.
- The ordering in `ixgbe_set_num_queues()` and `ixgbe_cache_ring_register()` is part of the behavior; reordering can accidentally select a less capable or incompatible feature layout.
- MSI-X fallback deliberately disables DCB, SR-IOV, and RSS. Code that assumes those feature flags survive interrupt negotiation would be wrong.
- q_vectors are freed with `kfree_rcu()` after `__netif_napi_del()` because statistics can still access rings; direct freeing would risk use-after-free.
- FCoE and DCB paths are conditionally compiled, so changes need coverage across multiple build configurations.
- XDP rings share Tx-vector accounting but have distinct adapter arrays and locks; distribution mistakes can leave XDP queue pointers unset or assigned to the wrong vector.
- `ixgbe_tx_ctxtdesc()` advances the ring index before descriptor fields are filled; callers must ensure ring space and ordering are already handled.

## Test/Build Signals

- Build signals: compile with and without `CONFIG_IXGBE_DCB`, `IXGBE_FCOE`, and `CONFIG_IXGBE_DCA` to cover conditional branches and referenced helpers.
- Initialization signal: `ixgbe_init_interrupt_scheme()` should log final multiqueue status and populate `adapter->q_vector`, ring arrays, queue counts, and register indices.
- Interrupt fallback signal: forced MSI-X allocation failure should disable incompatible features, recalculate to one q_vector, and either set MSI or use legacy interrupts without leaking `msix_entries`.
- Queue topology signal: DCB, SR-IOV/VMDq, RSS, FCoE, and XDP configurations should produce expected `num_rx_queues`, `num_tx_queues`, `num_xdp_queues`, pool counts, traffic-class mappings, and ring `reg_idx` values.
- Teardown signal: `ixgbe_clear_interrupt_scheme()` should clear queue counts, remove NAPI, null adapter ring pointers, and disable MSI-X/MSI state.
- Descriptor signal: Tx context descriptor tests should verify descriptor type bits, endian conversions, and `next_to_use` wraparound.
