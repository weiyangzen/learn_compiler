# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_virtchnl_pf.c

## Purpose
This file implements the PF-side SR-IOV virtual channel support for the Intel i40e driver. It owns VF lifecycle management, VF resource allocation, queue and interrupt mapping, VF reset handling, PF-to-VF notifications, VF-to-PF virtchnl request dispatch, and host netlink operations such as setting VF MAC, VLAN, bandwidth, trust, spoof check, link state, and stats.

## Important APIs/Data Structures
- Public entry points include `i40e_alloc_vfs`, `i40e_free_vfs`, `i40e_pci_sriov_configure`, `i40e_reset_vf`, `i40e_reset_all_vfs`, `i40e_vc_process_vf_msg`, `i40e_vc_process_vflr_event`, and the `i40e_ndo_set_vf_*` / `i40e_ndo_get_vf_config` / `i40e_get_vf_stats` host-control handlers.
- `struct i40e_vf` from the companion header is the central state object. This file reads and mutates its `vf_states`, `vf_caps`, LAN VSI ids, queue counts, default MAC, port VLAN, trust/spoof flags, ADq channels, cloud filters, and RDMA queue-vector list.
- Virtchnl payloads are consumed through types such as `virtchnl_version_info`, `virtchnl_vf_resource`, `virtchnl_vsi_queue_config_info`, `virtchnl_irq_map_info`, `virtchnl_queue_select`, `virtchnl_ether_addr_list`, `virtchnl_vlan_filter_list`, `virtchnl_rss_key`, `virtchnl_rss_lut`, `virtchnl_filter`, and `virtchnl_tc_info`.
- Hardware programming goes through i40e AQ helpers and register accessors including `i40e_aq_send_msg_to_vf`, queue context setters, `wr32`, `rd32`, `i40e_write_rx_ctl`, `i40e_flush`, and queue control helpers.

## Control Flow
- SR-IOV enablement enters through `i40e_pci_sriov_configure`, serializes with `__I40E_VIRTCHNL_OP_PENDING`, enables VEB mode as needed, allocates VF objects, enables PCI SR-IOV, initializes default VF caps, and resets all VFs so resources are allocated in the normal reset path.
- VF reset is staged: `i40e_trigger_vf_reset` clears active/init state and triggers hardware or acknowledges FLR, `i40e_reset_vf` polls for reset completion and stops rings, and `i40e_cleanup_reset_vf` disables promisc, frees/reallocates VSI resources, restores mappings, marks the VF active, and writes `VIRTCHNL_VFR_VFACTIVE`.
- VF messages enter `i40e_vc_process_vf_msg`, are bounds-checked against the PF VF array, rejected if disabled, validated by `virtchnl_vc_validate_vf_msg`, then dispatched by opcode to version, resource negotiation, queue config, IRQ map, queue enable/disable, MAC/VLAN, RSS, RDMA, ADq, cloud filter, stats, and reset handlers.
- Queue configuration maps VF-relative queues to PF queues, validates descriptor ring sizes, programs HMC TX/RX queue contexts, and updates VSI queue counts. IRQ mapping builds linked lists in VPINT/QINT registers from VF bitmaps.
- Host netdev operations validate the VF and wait for init before modifying persistent VF settings, often reset the VF afterward so guest-visible resources are rebuilt around the new policy.

## Dependencies
- Includes `i40e.h`, `i40e_lan_hmc.h`, and `i40e_virtchnl_pf.h`.
- Depends on Linux PCI SR-IOV, netdevice VF ndo APIs, virtchnl ABI definitions, i40e VSI/filter/queue/RSS/AQ helpers, hlist/hash list primitives, bit operations, and register definitions.
- Uses client notification hooks for RDMA/iWARP integration and VF enable/reset notifications.

## Integration Points
- Called from PCI SR-IOV sysfs configuration, PF service/reset paths, AdminQ/ARQ virtual channel handling, VFLR interrupt processing, and netdev VF configuration operations.
- Sends asynchronous PF events such as link change and reset impending to VFs with `VIRTCHNL_OP_EVENT`.
- Cooperates with the iavf VF driver via virtchnl version/resource negotiation and operational opcodes.
- ADq support integrates queue-channel allocation, additional VF VSIs, bandwidth limits, and cloud filter programming.

## Risks
- VF message handlers must validate all VF-provided ids, queue maps, sizes, and counts; missed validation can let a VF program another VF/PF resource or invalid hardware context.
- Reset paths are timing-sensitive and rely on state bits, PCI transaction quiescing, hardware status polling, and careful ordering to avoid DMA/IOMMU faults.
- ADq and cloud filter paths have complicated ownership rules around trust, spoof checking, VLAN/MAC ownership, and extra VSI cleanup.
- Filter accounting for trusted/untrusted VFs must stay synchronized with VSI hash lists to avoid over-allocation or incorrectly denying legitimate changes.
- Many host controls serialize with a single PF state bit; missing a clear on an error path would block later VF operations.

## Test/Build Signals
- Compiles as part of the i40e driver when SR-IOV/virtchnl support is enabled.
- Useful runtime signals include SR-IOV enable/disable, VF driver probe, virtchnl version/resource exchange, VF reset/FLR, queue enable/disable, MAC/VLAN operations through `ip link`, RSS config, ADq channel setup, and VF stats reads.
- Kernel logs from this file are important diagnostics for invalid VF messages, reset timeouts, AQ failures, filter limits, unsupported opcodes, and host policy denials.
