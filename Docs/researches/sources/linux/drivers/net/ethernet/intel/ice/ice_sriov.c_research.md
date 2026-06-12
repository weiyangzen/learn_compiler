# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_sriov.c

## Purpose
`ice_sriov.c` implements SR-IOV virtual function lifecycle and host-side VF configuration for the ICE driver. It enables/disables VFs, allocates per-VF queues and MSI-X vectors, creates VF VSIs, maps hardware resources, handles VF reset/VFLR and malicious-driver events, and implements netdev VF management operations such as MAC, VLAN, trust, spoof check, link state, bandwidth, MSI-X count, and stats.

## Important APIs/Data Structures
- Public lifecycle/config APIs include `ice_sriov_configure`, `ice_free_vfs`, `ice_process_vflr_event`, `ice_sriov_get_vf_total_msix`, `ice_sriov_set_msix_vec_count`, `ice_restore_all_vfs_msi_state`, and netdev VF operation helpers.
- `struct ice_pf` owns the VF table, PF hardware state, IRQ tracker, PCI device, flags, and state bits.
- `struct ice_vfs` contains VF hash table state, table lock, per-VF queue/vector sizing, and MDD print timing.
- `struct ice_vf` stores VF ID, PCI VF device, VSI indexes, reset operations, queue/MSI-X allocation, MAC/VLAN/trust/spoof/link/bandwidth state, MDD counters, locks, and refcount.
- `ice_sriov_vf_ops` supplies SR-IOV-specific reset and cleanup callbacks for generic VF code.
- Hardware mapping uses registers such as `VPINT_ALLOC`, `VPINT_ALLOC_PCI`, `GLINT_VECT2FUNC`, `VPLAN_TX_QBASE`, `VPLAN_RX_QBASE`, `VFGEN_RSTAT`, and VFLR/reset status registers.

## Control Flow
- Enabling VFs starts in `ice_sriov_configure`, which validates capability/state, then calls `ice_pci_sriov_ena`. That function handles zero as teardown and nonzero as enable.
- `ice_ena_vfs` disables global interrupt handling for VFLR, enables PCI SR-IOV, locks the VF table, computes per-VF resources, creates VF entries, starts VFs, rearms interrupts, and sets SR-IOV state. Error paths unwind VF entries, PCI SR-IOV, and interrupts.
- `ice_create_vf_entries` allocates each `ice_vf`, initializes refcount and default state, assigns SR-IOV VF ops, finds the PCI VF device, and inserts it into the hash table.
- `ice_start_vfs` clears reset triggers, allocates IRQs, creates/configures VF VSIs, attaches each VF to eswitch, marks VF init, enables hardware MSI-X and queue mappings, and writes VF active reset status.
- Teardown through `ice_free_vfs` serializes with `ICE_VF_DIS`, disables PCI SR-IOV when possible, detaches VFs, disables queues, frees IRQs, disables mappings, frees VF VSI/control resources, clears VFLR bits, removes VF entries, and clears SR-IOV flags.
- Reset handling uses the `ice_sriov_vf_ops` callbacks to clear reset state, mailbox registers, trigger/poll/clear reset, and restore mappings after VSI rebuild. `ice_process_vflr_event` scans GLGEN VFLR status and resets affected VFs.
- Host configuration operations obtain a referenced VF, verify readiness, often take `vf->cfg_lock`, update VF state, program VSI/hardware helpers, and reset or notify the VF when required.
- MSI-X resizing disables current mappings, frees IRQs, optionally remaps inactive VFs, applies new vector/queue counts, rebuilds the VF VSI, reenables mappings, and rolls back on failure.

## Dependencies
- Includes core ICE, VF private/lib, base/lib/filter/DCB/flow/eswitch/flex-pipe/VLAN headers and virt allowlist support.
- Uses Linux PCI SR-IOV APIs, PCI config access, RCU hash traversal, krefs, mutexes, bit operations, network VF configuration structures, VLAN protocol constants, and register IO helpers.
- Depends on ICE helper APIs for VF lookup/refcounting/readiness, VSI setup/release/rebuild, eswitch attach/detach, IRQ allocation/free, queue disable, spoof check, bandwidth limits, link notification, VLAN state helpers, stats update, and reset orchestration.

## Integration Points
- Sysfs SR-IOV writes enter through `ice_sriov_configure`; PCI VF MSI-X sysfs support uses `ice_sriov_get_vf_total_msix` and `ice_sriov_set_msix_vec_count`.
- PF netdev `ndo_set_vf_*` and `ndo_get_vf_*` operations call the MAC, VLAN, trust, spoof check, link state, bandwidth, config, and stats helpers in this file.
- VF VSI setup integrates with scheduler/queue allocation through common VSI setup and bandwidth helpers.
- Eswitch integration attaches/detaches VFs during VF lifecycle and restricts trusted VF configuration in switchdev mode.
- Interrupt and reset paths integrate with PF OICR/VFLR handling, VF mailbox state, and generic VF reset code through `ice_vf_ops`.

## Risks
- Several flows depend on strict lock ordering between `pf->vfs.table_lock`, `vf->cfg_lock`, RCU traversal, and VF krefs; mistakes can race teardown, reset, and netdev configuration.
- `ice_create_vf_entries` assumes a matching `vfdev` is found before `pci_dev_get(vfdev)`; if not, null handling depends on PCI helper behavior and should be scrutinized.
- Resource sizing must balance MSI-X, Tx queues, and Rx queues across all VFs. Insufficient resources can fail enable, while resize rollback must restore both IRQ allocation and VSI queue counts.
- Scattered queue mapping is explicitly not implemented for VF Tx/Rx mapping; unexpected scattered mode only logs errors and does not program equivalent mappings.
- Teardown skips `pci_disable_sriov` when VFs are assigned, leaving host-side cleanup constrained by passthrough state.
- VF bandwidth min-rate checks depend on current link speed and accumulated VF state; concurrent updates could oversubscribe if not serialized at the right layer.
- MSI-X remapping touches other inactive VFs while resizing one VF; failure handling must keep all affected VFs mapped to valid vector ranges.

## Test/Build Signals
- Build should validate SR-IOV and non-SR-IOV configurations, PCI register macros, VF hash iteration macros, and netdev VF operation prototypes.
- Runtime tests should cover enabling zero and nonzero VF counts, insufficient vector/queue resources, VF VSI setup failure unwind, assigned-VF teardown refusal, VFLR handling, MDD print rate limiting, and PF FLR MSI restoration.
- Netdev tests should cover duplicate and changed MAC/VLAN/trust/spoof/link/bandwidth settings, invalid VLAN TPIDs, DCB blocking min Tx rate, oversubscribed min Tx rates, stats retrieval, and MSI-X resize/rollback.
- Hardware validation is required for register mapping, VF reset status transitions, mailbox clearing, and PCI transaction-pending polling.
