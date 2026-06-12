# Research: sources/linux/drivers/net/ethernet/ibm/ibmvnic.h

## Purpose
`ibmvnic.h` defines the IBM VNIC protocol constants, wire-format descriptors, capability and command enums, queue structures, buffer pool structures, reset/state types, tunables, and the main adapter-private state used by `ibmvnic.c`. It is the local contract between the Linux driver implementation and the VIOS/hypervisor CRQ and sub-CRQ protocol.

## Important APIs/Data Structures
- Top-level constants define driver identity, default IO entitlement, maximum queue/ring sizes, indirect descriptor limits, TSO pool sizing, long-term buffer sizing, buffer header overhead, and reset delay.
- Login and offload buffers include `struct ibmvnic_login_buffer`, `struct ibmvnic_login_rsp_buffer`, `struct ibmvnic_query_ip_offload_buffer`, and `struct ibmvnic_control_ip_offload_buffer`; these are packed/aligned DMA-visible protocol payloads.
- Statistics and diagnostics are represented by `struct ibmvnic_statistics`, per-queue `struct ibmvnic_tx_queue_stats` and `struct ibmvnic_rx_queue_stats`, VPD storage, firmware component/trace records, and ACL records.
- TX/RX descriptor structs include `ibmvnic_tx_desc`, header descriptors, SGE descriptors, TX completion descriptors, RX completion descriptors, and RX buffer-add descriptors. Flags encode checksum, LSO, protocol, VLAN, completion, and RX checksum/VLAN status.
- Control-plane message structs are collected in `union ibmvnic_crq`, covering version exchange, capability query/request, login, physical/logical link, IP offload, statistics, error indication, MAC, multicast, VPD, ACL, tune, map, and unmap commands.
- `enum ibmvnic_rc_codes`, `enum ibmvnic_capabilities`, `enum ibmvnic_error_cause`, `enum ibmvnic_commands`, and CRQ type/format enums give numeric protocol values used by the implementation.
- `union sub_crq`, `struct ibmvnic_crq_queue`, `struct ibmvnic_sub_crq_queue`, and `struct ibmvnic_ind_xmit_queue` model the control queue, data queues, and indirect descriptor arrays.
- `struct ibmvnic_long_term_buff`, `struct ibmvnic_ltb_set`, `struct ibmvnic_tx_pool`, and `struct ibmvnic_rx_pool` model reusable DMA regions and their per-packet bookkeeping.
- `enum vnic_state`, `enum ibmvnic_reset_reason`, `struct ibmvnic_rwi`, and `struct ibmvnic_tunables` define the driver's reset and configuration state machine.
- `struct ibmvnic_adapter` aggregates all runtime state: VIO/netdev pointers, CRQ/sCRQ pointers, offload buffers, VPD, stats, link state, login buffers, capabilities, NAPI, TX/RX pools, completions, locks, work items, reset flags, desired/fallback tunables, and map-id bitmap.

## Control Flow
- This header has no executable control flow, but its types drive the implementation's phases.
- CRQ command structs and enums define the initialization sequence used by the C file: CRQ init, version exchange, capability query, capability request, offload negotiation, login, map/unmap, and link state.
- Sub-CRQ descriptors define data flow after login: RX buffer-add descriptors are posted to VIOS, RX completion descriptors return packets, TX descriptors submit packets, and TX completion descriptors release TX buffers.
- State and reset enums define how the worker distinguishes probing, probed, open, closing, closed, removing, removed, down, failover, mobility, fatal, non-fatal, timeout, parameter-change, and passive-init cases.
- Tunable fields in `struct ibmvnic_adapter` allow MTU, queue count, and ring-size requests to be staged and rolled back around reset-driven reconfiguration.

## Dependencies
- Requires Linux kernel networking types such as `struct net_device`, `struct napi_struct`, `struct sk_buff`, Ethernet address sizing, and cacheline alignment annotations through the including C file's headers.
- Uses kernel scalar and endian types including `u8`, `u16`, `u32`, `u64`, `__be16`, `__be32`, and `__be64`.
- Depends on DMA and synchronization types such as `dma_addr_t`, `atomic_t`, `spinlock_t`, `mutex`, `completion`, `tasklet_struct`, `work_struct`, `delayed_work`, `list_head`, `hlist_node`, and `cpumask_var_t`.
- Depends on architecture constants such as `MAX_PAGE_ORDER` and `PAGE_SIZE` for long-term buffer sizing.

## Integration Points
- `ibmvnic.c` includes this header and uses almost every definition directly.
- The packed/aligned protocol structs are integration points with VIOS firmware and the Power hypervisor; their layout and endian annotations must match the external protocol.
- The netdevice private area is expected to contain `struct ibmvnic_adapter`, so callback code retrieves this state with `netdev_priv()`.
- Queue and buffer structs bridge Linux SKB ownership to VIOS descriptor correlators and map IDs.
- Capability enum values map firmware-reported limits into netdevice MTU, queue, feature, and ethtool settings.

## Risks
- Wire-format structs are packed and firmware-visible. Reordering fields, changing sizes, or removing alignment can break CRQ/sCRQ compatibility.
- Several numeric constants encode resource limits, especially long-term buffer sizing and the 255 map-id protocol limit. Changing them can exceed VIOS mapping limits or kernel allocation limits.
- `MAX_MAP_ID` is 255 while map ID 0 is reserved by the implementation; bitmap sizing and map ID type width must remain aligned.
- `IBMVNIC_ONE_LTB_SIZE` and `IBMVNIC_LTB_SET_SIZE` assumptions are mirrored by mapping helpers in the C file; changing allocation strategy requires updating buffer-to-LTB mapping logic.
- The header defines duplicate `INITIAL_VERSION_IOB` macros for different offload/control buffers, so edits around version constants should avoid accidental semantic changes.
- Many adapter fields are shared between interrupts, NAPI, tasklets, workqueues, and rtnl paths; their locking expectations are documented mostly in the implementation, not the structure definitions.

## Test/Build Signals
- A successful build of `ibmvnic.c` is the main validation signal for this header, because it exercises the full type and constant surface.
- Layout-sensitive changes should be checked with compiler warnings for packed/aligned structures and runtime protocol negotiation with a VIOS partner.
- Traffic tests should exercise TX/RX descriptor flags, VLAN insertion/stripping, checksum offload, TSO descriptors, RX buffer-add descriptors, and TX completion correlators.
- Reset and reconfiguration tests should validate state and reset enums, tunables, map-id tracking, long-term buffer sets, and adapter fields across failover, mobility, MTU, ring, and channel changes.
