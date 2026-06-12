# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k.h

## Purpose
`fm10k.h` is the central private header for the fm10k driver. It defines driver limits, ring and queue-vector data structures, interface state, SR-IOV bookkeeping, MAC/VLAN request objects, inline helpers, and cross-file function prototypes.

## Important APIs and Data Structures
- Queue and descriptor structures include `struct fm10k_tx_buffer`, `struct fm10k_rx_buffer`, `struct fm10k_ring`, `struct fm10k_ring_container`, and `struct fm10k_q_vector`.
- `struct fm10k_intfc` is the main per-netdev private state, holding netdev/PCI pointers, rings, q_vectors, stats, hardware state, mailbox lock, work items, RSS tables, MAC/VLAN queues, debugfs entries, DCB state, and GLORT/VLAN state.
- SR-IOV state is represented by `struct fm10k_iov_data` with an RCU-managed flexible array of `struct fm10k_vf_info`.
- State and flag bitmaps use `enum fm10k_state_t`, `enum fm10k_flags_t`, and `enum fm10k_ring_state_t`.
- Inline helpers include mailbox locking, Rx descriptor status testing, unused descriptor calculation, descriptor address macros, and ring iteration.

## Control Flow
The header itself has no runtime control flow, but it defines how code coordinates: state bits gate reset/service/macvlan work, ring containers bind rings to NAPI vectors, and prototypes divide implementation across main, PCI, netdev, ethtool, IOV, debugfs, and DCB files. Conditional sections provide real debugfs/DCB prototypes when enabled and inline no-op stubs otherwise.

## Dependencies
- Includes Linux networking, PCI, cpumask, VLAN, and rtnetlink headers.
- Includes `fm10k_pf.h` and `fm10k_vf.h`, which supply hardware-specific structures, constants, and operations.
- References descriptor and hardware types from the fm10k type headers through the PF/VF include path.

## Integration Points
- Every fm10k implementation file includes this header for shared private state and prototypes.
- Netdev operations use `struct fm10k_intfc`, rings, and MAC/VLAN request queue definitions.
- PCI setup/teardown uses q_vector, MSI-X, workqueue, and state-bit definitions.
- Ettool, debugfs, DCB, and SR-IOV files plug into the prototypes and conditionally compiled sections here.

## Risks
- `struct fm10k_intfc` is broad shared state; field lifetime and locking rules must be respected across reset, service work, NAPI, ethtool, and SR-IOV paths.
- Flexible array and RCU use in `struct fm10k_iov_data` requires readers to hold RCU protection or otherwise synchronize.
- Descriptor and ring count constants are hardware limits; mismatches can corrupt DMA rings or expose invalid ethtool settings.
- Conditional stubs can hide missing behavior in builds without debugfs/DCB, so callers must not rely on side effects when those configs are disabled.

## Test and Build Signals
- Build coverage across all fm10k source files catches prototype and structure drift.
- Runtime signals include successful queue allocation, NAPI operation, ethtool ring/channel changes, debugfs directory creation when enabled, DCB ops when enabled, and SR-IOV VF management.
