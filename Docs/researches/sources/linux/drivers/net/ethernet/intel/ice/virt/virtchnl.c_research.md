# Research: sources/linux/drivers/net/ethernet/intel/ice/virt/virtchnl.c

## Purpose

This file is the ICE PF-side virtchnl mailbox dispatcher and handler collection for VFs. It negotiates VF API/resources, sends link/reset events, processes VF requests for MAC/VLAN/RSS/queues/stats/QoS/PTP, and switches behavior for normal SR-IOV versus representor/switchdev mode.

## Important APIs/Data Structures

- Public entry points: `ice_vc_send_msg_to_vf()`, `ice_vc_notify_vf_link_state()`, `ice_vc_notify_link_state()`, `ice_vc_notify_reset()`, `ice_vc_isvalid_vsi_id()`, `ice_vf_ena_vlan_promisc()`, `ice_is_vlan_promisc_allowed()`, `ice_virtchnl_set_dflt_ops()`, `ice_virtchnl_set_repr_ops()`, and `ice_vc_process_vf_msg()`.
- `ice_virtchnl_dflt_ops` and `ice_virtchnl_repr_ops` define per-mode handler tables.
- Virtchnl payloads include `virtchnl_version_info`, `virtchnl_vf_resource`, MAC address lists, VLAN filter lists, VLAN v2 capability/setting structures, queue selectors, QoS capability lists, and PTP time/capability structures.
- VF state and policy fields such as `vf->vf_states`, `vf->driver_caps`, `vf->trusted`, `vf->pf_set_mac`, `vf->vlan_v2_caps`, and `vf->virtchnl_ops` drive validation and dispatch.

## Control Flow

Mailbox events enter `ice_vc_process_vf_msg()`. It resolves the VF by ID, locks `vf->cfg_lock`, checks mailbox-abuse state when provided, rejects disabled VFs, validates the raw virtchnl message, checks the opcode allowlist, and switches on the opcode. Each case calls the corresponding operation from `vf->virtchnl_ops` and most handlers respond with `ice_vc_send_msg_to_vf()`.

Resource negotiation starts with `ice_vc_get_ver_msg()` and `ice_vc_get_vf_res_msg()`, which set VF driver capabilities, expose one static VF VSI ID, populate queue/RSS/vector sizes, install allowlists, and mark the VF active. MAC handlers enforce trusted/admin MAC restrictions and LLDP multicast policy. VLAN handlers support legacy VLAN offload plus VLAN v2 capabilities for SVM/DVM and inner/outer offloads. RSS calls are delegated to `rss.c`; queue calls are delegated to `queues.c`; FDIR calls are delegated to `fdir.c`.

## Dependencies

The file includes `queues.h`, `rss.h`, `allowlist.h`, ICE VF/VSI/PF internals, VLAN ops, DCB, flex pipe, flow filter helpers, and Linux virtchnl definitions. It depends on admin queue send functions, mailbox overflow tracking, VF lookup/refcounting, VLAN operation tables, MAC filter programming, and PTP source clock access.

## Integration Points

This is the central integration point between the common mailbox event path and feature-specific VF handlers. It installs default or representor ops into each VF, calls into RSS, queue, FDIR, VLAN, DCB/QoS, and PTP subsystems, and sends asynchronous link/reset events to individual VFs or all VFs on a PF.

## Risks

The dispatcher accepts raw mailbox buffers, so correctness relies on `virtchnl_vc_validate_vf_msg()` and per-handler validation. Policy-sensitive code intentionally returns success in some untrusted VF cases, which may hide denied operations from guests. VLAN behavior is mode-dependent and has many negotiated capability combinations, making regressions likely around SVM/DVM, port VLANs, promiscuous VLANs, and CRC stripping. Representor ops intentionally diverge from default MAC/promiscuous behavior and must stay in sync when new ops are added.

## Test/Build Signals

Build coverage requires `CONFIG_PCI_IOV` and ICE virtchnl sources. Runtime signals include successful VF version/resource negotiation, link-change event delivery, MAC/VLAN add/delete behavior for trusted and untrusted VFs, VLAN v2 capability negotiation in SVM and DVM, mailbox overflow handling, RSS opcode dispatch, and switchdev representor behavior.
