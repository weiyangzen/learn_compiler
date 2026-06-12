# Research: sources/linux/include/linux/qed/qed_if.h

## Purpose
`qed_if.h` is the central public QED interface. It defines common device lifecycle operations, PF resource parameters for each protocol, interrupt/status-block handling, link and DCB state, NVM/devlink/recovery hooks, debug macros, field manipulation macros, and shared Ethernet statistics.

## Important APIs/Data Structures
- DCB/LLDP/TLV data: `struct qed_dcbx_*`, `struct qed_mfw_tlv_eth`, `struct qed_mfw_tlv_fcoe`, `struct qed_mfw_tlv_iscsi`, and generic TLV structures.
- PF parameters: `struct qed_eth_pf_params`, `qed_fcoe_pf_params`, `qed_iscsi_pf_params`, `qed_nvmetcp_pf_params`, `qed_rdma_pf_params`, and aggregate `struct qed_pf_params`.
- Device/link/interrupt state: `struct qed_dev_info`, `struct qed_link_params`, `struct qed_link_output`, `struct qed_probe_params`, `struct qed_slowpath_params`, `struct qed_int_info`, and `struct qed_sb_info`.
- Common callbacks/ops: `struct qed_common_cb_ops`, `struct qed_selftest_ops`, and `struct qed_common_ops`.
- Inline helpers/macros: `qed_sb_update_sb_idx`, `qed_sb_ack`, `internal_ram_wr`, `SET_FIELD`, `GET_FIELD`, `SET_MFW_FIELD`, debug print macros, and RSS constants.

## Control Flow
Clients use this interface for the shared lifecycle: `probe`, optional `update_pf_params`, `slowpath_start`, interrupt allocation/status-block setup, protocol-specific start/queue setup, link/filter/runtime operations, recovery or diagnostics as needed, protocol stop, `slowpath_stop`, and `remove`. Status blocks are polled/acknowledged through inline helpers that read producer indexes and write IGU acknowledgements.

## Dependencies
It includes Linux networking, PCI, interrupt, skbuff, I/O, compiler, kernel, list, slab, ethtool, devlink, and endian headers, plus `common_hsi.h`, `qed_chain.h`, and `io-64-nonatomic-lo-hi.h`.

## Integration Points
- Every public protocol interface references `struct qed_dev`, `struct qed_dev_info`, common ops, callbacks, or PF parameters from this header.
- `qed_chain` allocation is exposed via `qed_common_ops.chain_alloc` and `chain_free`.
- Link, DCB, devlink health, NVM flashing, doorbell recovery, and recovery operations integrate QED with kernel networking and management subsystems.
- Field macros are used with `_MASK`/`_SHIFT` constants across common and protocol HSI headers.

## Risks
- Common ops are a broad ABI surface; changing signatures breaks all protocol clients.
- Status-block acknowledgement writes require correct ordering and IGU address setup; errors can stall or flood interrupts.
- PF parameters must be updated before slowpath start as documented; late changes may not affect resource allocation.
- Conditional features and optional callback pointers need runtime guarding.
- Debug macros assume `cdev` has `dp_level`, `dp_module`, and name accessors compatible with the implementation.

## Test/Build Signals
- Full QED build coverage is required because this header fans out to all protocol clients.
- Runtime signals include successful probe/remove, slowpath start/stop, interrupt allocation and acknowledgement, link changes, NVM/devlink operations, coalescing, LED, recovery, and status-block debug reads.
- Static analysis should watch endian conversions, I/O memory pointer use, and format-string annotations.
