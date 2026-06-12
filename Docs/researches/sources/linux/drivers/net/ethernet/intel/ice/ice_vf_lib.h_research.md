# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vf_lib.h

## Purpose
`ice_vf_lib.h` defines the main VF data model and public PF/VF helper interface for the ice SR-IOV implementation. It centralizes VF state bits, capability tracking, queue limits, VF operations callbacks, VF table iteration helpers, and public APIs used by the wider driver when SR-IOV is enabled.

## Important APIs/Data Structures
The most important data structure is `struct ice_vf`, which holds identity (`vf_id`, `vfdev`), PF/VSI links, FDIR state, RSS parser/profile state, hash configuration, permanent/current MACs, queue enable bitmaps, port VLAN data, mailbox tracking, trust/spoof/link flags, MSI-X allocation, host rate limits, runtime state bitmap, virtchnl caps and ops, devlink port data, LLDP rule IDs, and per-queue bandwidth settings. `struct ice_vfs` owns the PF's hash table and table lock. `struct ice_vf_ops` abstracts hardware-family-specific reset, mailbox, IRQ, and cleanup behavior. Inline helpers expose port VLAN fields and LLDP enablement.

## Control Flow
Consumers include this header to access VF state and call public helper functions. Under `CONFIG_PCI_IOV`, full function declarations are available. Without PCI IOV, stubs return safe defaults such as `NULL`, `false`, `0`, or `-EOPNOTSUPP`, allowing non-SR-IOV builds to compile. Iteration macros encode the required locking discipline: `ice_for_each_vf` requires `pf->vfs.table_lock`, while `ice_for_each_vf_rcu` requires `rcu_read_lock`.

## Dependencies
The header depends on Linux types, hash tables, bitmaps, mutexes, PCI, devlink, and `linux/avf/virtchnl.h`. Driver dependencies include `ice_type.h`, `ice_flow.h`, `virt/fdir.h`, and `ice_vsi_vlan_ops.h`, reflecting that a VF carries hardware, flow director, virtchnl, VLAN, and VSI-facing state.

## Integration Points
`ice_vf_lib.c` implements the declared APIs. Virtchnl modules use `struct ice_vf` extensively for request validation and response behavior. VLAN modules read `port_vlan_info` through inline helpers. FDIR code uses `vf->fdir`, `fdir_prof_info`, and `rss_prof_info`. Mailbox handling uses `vf->mbx_info` and opcode allowlist state. Queue modules use `txq_ena`, `rxq_ena`, `qs_bw`, and `num_vf_qs`.

## Risks
Because `struct ice_vf` is shared across many subsystems, field semantics must remain stable across reset, resource negotiation, and teardown. The header documents but cannot enforce VF hash-table lock/RCU requirements. The fallback stubs can hide missing SR-IOV build coverage if code paths are not tested with `CONFIG_PCI_IOV=y`.

## Test/Build Signals
Compilation should be checked with and without `CONFIG_PCI_IOV`. Runtime signals include correct VF lookup/reference behavior, no use-after-free during VF removal, correct port VLAN reporting to other modules, and expected queue/capability state after VF resource negotiation and reset.
