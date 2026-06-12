# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_flows.c

## Purpose

`otx2_flows.c` manages NPC MCAM flow entries for ntuple filters, default unicast/VLAN/VF VLAN flows, tc-related flow lists, RX VLAN offload rules, and CGX/RPM DMAC filter integration. It is the backend for ethtool RX NFC rules, devlink MCAM count changes, PF unicast filtering, RSS context cleanup, and VLAN offload programming.

## Important APIs and Data Structures

The local `struct otx2_flow` stores an ethtool flow spec, list node, user location, hardware entry, VF target data, RSS context, and rule-type bits for DMAC filters or PFC flow-control rules.

Exported APIs include MCAM lifecycle functions (`otx2_mcam_flow_init`, `otx2vf_mcam_flow_init`, `otx2_mcam_entry_init`, `otx2_alloc_mcam_entries`, `otx2_mcam_flow_del`, `otx2_destroy_ntuple_flows`, `otx2_destroy_mcam_flows`), ethtool flow operations (`otx2_add_flow`, `otx2_remove_flow`, `otx2_get_flow`, `otx2_get_all_flows`, `otx2_get_maxflows`), MAC filter operations, RSS context cleanup, RX VLAN offload operations, and DMAC reinstall/update helpers.

`struct otx2_flow_config` supplies `flow_ent`, `def_ent`, offsets for VF VLAN/unicast/RX VLAN entries, flow lists, DMAC bitmap/index state, counts, and capability flags.

## Control Flow

Initialization allocates `flow_cfg`, initializes flow lists and DMAC bitmap, sets default counts for PFs, allocates default MCAM entries for unicast/VLAN/VF VLAN, checks NPC field support, allocates ntuple MCAM entries, initializes MAC table and DMAC filter mapping, and sets capability flags.

Ntuple MCAM allocation frees previous entries, optionally queries CN20K profile/default rule data, allocates noncontiguous MCAM entries in chunks, sorts returned entries, and records the allocated count. Default MCAM initialization allocates X2 entries for unicast/VLAN functions and sets offsets.

Flow insertion validates ntuple support, queue/ring target, location, and duplicate state. It converts ethtool IPv4/IPv6/Ether/VLAN extension specs into `npc_install_flow_req` packet/mask/features, selects DROP/UCAST/RSS action, optionally targets a VF, and sends an install-flow mailbox message.

DMAC whitelist rules bypass MCAM rule installation. The driver detects simple Ethernet destination-MAC allow rules, allocates a DMAC bitmap slot, adds an implicit PF MAC filter if needed, and calls `otx2_dmacflt_add/update/remove`.

Flow removal finds the tracked flow, deletes the CGX/RPM DMAC filter or NPC MCAM entry, handles PFC BPID unmapping for PFC rules, removes the list node, and decrements the active flow count.

RX VLAN offload installs/deletes a default MCAM flow that matches the PF MAC and outer VLAN and then sends `nix_vtag_cfg` to enable or disable strip/capture.

## Dependencies

The file depends on `otx2_common.h`, Linux IPv6 helpers, and sort support. It uses NPC mailbox message families for MCAM allocation/free/install/delete, field status, profile keyword sizing, default rule indexes, and VLAN tag configuration. It integrates with DMAC filter APIs, DCB/PFC APIs under `CONFIG_DCB`, RSS context handling, and netdev unicast list synchronization.

## Integration Points

`otx2_ethtool.c` calls this file for RX NFC get/list/insert/delete and RSS context deletion. `otx2_devlink.c` adjusts ntuple and unicast counts through MCAM APIs. `otx2_pf.c` initializes and destroys flow state, invokes RX VLAN offload on open/feature change, syncs unicast filters from `ndo_set_rx_mode`, reinstalls DMAC filters on open, and updates PF MAC DMAC flow after MAC changes through exported helpers declared in `otx2_common.h`.

## Risks

The mapping between user-visible flow locations and hardware entries is subtle because ntuple MCAM entries and DMAC filter slots share the same ethtool namespace. Incorrect `max_flows`, bitmap, or `flow->entry` handling can remove or update the wrong hardware resource.

The ethtool-to-NPC parser rejects unsupported partial masks and AH/ESP fields; relaxing these checks without matching hardware extraction support would install incorrect rules. CN20K keyword type selection depends on mailbox profile data and copies partial request structures, so structure layout changes matter.

Destroy paths delete list nodes and decrement `nr_flows`; double deletion or mismatched active counts would break devlink validation and ethtool counts. Default MCAM entry allocation failure can leave reduced feature support, so callers must honor capability flags.

## Test and Build Signals

Signals include successful PF/VF MCAM initialization, `NETIF_F_NTUPLE` exposure only when entries are allocated, ethtool rule add/get/list/delete for IPv4, IPv6, L4, Ether, VLAN, drop, queue, RSS, and VF-target actions, RX VLAN offload toggling, unicast filter sync, DMAC whitelist behavior, and cleanup on interface remove. CN20K builds should exercise X2/X4 keyword selection and default rule references.
