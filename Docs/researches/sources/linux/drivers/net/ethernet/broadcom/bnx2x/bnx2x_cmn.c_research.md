# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_cmn.c

## Purpose

This file implements common runtime operations for the `bnx2x` driver: fast-path TX/RX processing, NAPI and interrupt setup, queue and ring memory allocation, NIC load/unload, link reporting, RSS and traffic-class setup, MTU and feature changes, power management, and selected CNIC/FCoE integration support. It is the main bridge between netdev callbacks, hardware descriptor rings, and the slower firmware/ramrod setup paths declared elsewhere.

## Important APIs/Data Structures

- Exported driver operations include `bnx2x_nic_load`, `bnx2x_nic_unload`, `bnx2x_start_xmit`, `bnx2x_tx_int`, `bnx2x_change_mtu`, `bnx2x_fix_features`, `bnx2x_set_features`, `bnx2x_tx_timeout`, `bnx2x_setup_tc`, `bnx2x_select_queue`, `bnx2x_enable_msix`, `bnx2x_enable_msi`, `bnx2x_alloc_mem_bp`, and `bnx2x_free_mem_bp`.
- RX processing centers on `struct bnx2x_fastpath`, RX BD/CQE/SGE rings, `struct bnx2x_agg_info`, and helpers such as `bnx2x_rx_int`, `bnx2x_alloc_rx_data`, `bnx2x_tpa_start`, `bnx2x_tpa_stop`, and `bnx2x_reuse_rx_data`.
- TX processing centers on `struct bnx2x_fp_txdata`, `struct sw_tx_bd`, `bnx2x_start_xmit`, `bnx2x_free_tx_pkt`, `bnx2x_tx_split`, checksum/TSO parse BD helpers, and doorbell updates.
- Load/unload paths coordinate `struct bnx2x` state, firmware load codes, NAPI objects, IRQ vectors, slow-path objects, queue setup, RSS, MAC/VLAN filters, timers, CNIC, PTP, and management firmware shared-memory flags.
- Memory allocation helpers build status blocks, TX rings, RX descriptor/completion rings, SGE rings, TPA pools, firmware statistics buffers, and the top-level fastpath/txq arrays.

## Control Flow

NIC load begins in `bnx2x_nic_load()`: it initializes state, prepares ILT information for PFs, clears fastpath state, sizes RX buffers, allocates PF and fastpath memory, initializes VF state when needed, configures real netdev queue counts, sets up traffic classes, adds/enables NAPI, negotiates load with the MCP or no-MCP fallback, initializes hardware and function objects, requests interrupts, configures queues, enables RSS, programs the Ethernet MAC, initializes link/PTP/RX mode/VLAN filters, starts TX queues, starts timers, optionally loads CNIC, and waits for slow-path completions. Error labels unwind IRQs, NAPI, SKBs, SGEs, firmware stats, fastpath memory, and PF memory.

Fast-path receive is driven by MSI-X or shared interrupt handlers scheduling `bnx2x_poll()`. The poll function completes TX work for each CoS, runs `bnx2x_rx_int()` while CQEs are complete, and re-enables interrupts only after checking status-block indices with the required memory ordering. `bnx2x_rx_int()` handles slow-path CQEs, TPA start/stop CQEs, normal packets, DMA sync/unmap, small-packet copies, checksum validation, RSS hash propagation, PTP RX timestamps, VLAN acceleration, GRO delivery, and producer updates.

Transmit starts in `bnx2x_start_xmit()`. It selects the mapped TX queue, checks descriptor availability, classifies checksum/GSO/encapsulation requirements, optionally linearizes SKBs that violate firmware fetch limits, DMA maps the linear area and fragments, fills start and parse BDs, handles VLAN and VF MAC enforcement metadata, supports TSO header splitting and PTP TX timestamp scheduling, updates producers with memory barriers, rings the doorbell, and stops/wakes netdev queues based on descriptor availability. Completions are reclaimed by `bnx2x_tx_int()` and packet cleanup uses `bnx2x_free_tx_pkt()`.

Unload in `bnx2x_nic_unload()` reverses the load sequence: it marks OS/management state inactive, handles recovery edge cases, stops VF/CNIC activity, disables TX and timers, stops statistics, drains TX queues when appropriate, closes VF or chip resources, disables interrupts/NAPI and frees IRQs, squeezes slow-path objects, frees SKBs/SGEs/fastpath/CNIC/PF memory, updates recovery flags for parity attentions, clears PF load state, and returns to `BNX2X_STATE_CLOSED`.

## Dependencies

- Linux networking and DMA APIs: SKB helpers, NAPI, GRO, VLAN acceleration, netdev queue APIs, traffic classes, MSI/MSI-X, PCI power management, DMA mapping, timers, workqueues, and rtnl locking.
- Internal `bnx2x` headers provide register macros, chip predicates, ring constants, slow-path object APIs, initialization routines, firmware command helpers, link helpers, SR-IOV/VF-PF calls, PTP hooks, DCB hooks, and statistics functions.
- Firmware/HW contracts appear through ramrods, status blocks, CQEs, BDs, doorbells, shared-memory fields, MCP commands, CIDs, and status-block acknowledgements.

## Integration Points

- Netdev integration: transmit, MTU changes, feature changes, traffic class setup, queue selection, TX timeout handling, carrier updates, and queue start/stop.
- Interrupt integration: MSI-X fastpath handler `bnx2x_msix_fp_int`, slowpath/default interrupt setup, NAPI scheduling, status-block acknowledgement, and MSI/INTx fallback.
- Firmware integration: load/unload requests, function start/hardware init, queue setup, RSS ramrods, MAC/VLAN filters, MCP driver-state updates, management dump updates, and DCBX initiation.
- Storage/offload integration: CNIC queue allocation/loading, FCoE queue selection and WWN reporting, special FCoE RX/TX queue handling, and storage-only MF mode restrictions.
- Virtualization integration: VF initialization, VF queue setup, VF MAC configuration, VF close, and PF-to-VF link/channel notifications.

## Risks

- Descriptor producer updates rely on explicit barriers before firmware-visible producer writes and doorbells. Weakening ordering can cause firmware to read incomplete BDs.
- RX CQE processing relies on marker seeding and an `rmb()` before reading DMA-written CQE fields. Missing that ordering can corrupt TPA state or deliver malformed SKBs.
- Load and unload have many interdependent resources. Any unwind change can leak DMA memory, leave NAPI registered, leave IRQs active, or notify firmware out of order.
- Queue resizing on low memory moves fastpath, slow-path object, stats, and TX queue contents; mistakes can leave stale pointers or duplicate TPA pools.
- Feature and MTU changes may trigger reloads. Reload while VFs, recovery, CNIC, PTP, or storage-only modes are active has extra restrictions and side effects.
- TX encapsulation, checksum, and GSO parse-BD setup is chip-generation-specific; incorrect flags can produce bad offloads or dropped packets.

## Test/Build Signals

- Build signal: this file must link with the other objects named by the `bnx2x` Makefile, including optional SR-IOV symbols when configured.
- Load/unload signal: `ip link set dev <iface> up/down`, module load/unload, suspend/resume, and reload paths should complete without leaked IRQ/NAPI/DMA resources.
- Traffic signal: RX/TX with checksum offload, TSO/GSO, VLAN tags, RSS, GRO/LRO/TPA, jumbo MTU, and tunneled encapsulation exercises the major fast-path branches.
- Interrupt signal: MSI-X multi-queue, single MSI-X fallback, MSI, and INTx configurations should all deliver completions and re-enable interrupts correctly.
- Failure/recovery signal: TX timeout, DMA mapping failures, low-memory queue allocation, parity recovery unload, and MCP/no-MCP load paths are important negative-path checks.
