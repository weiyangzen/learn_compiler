# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_pf.c

## Purpose
PF-specific FM10K hardware support. This file wires `fm10k_pf_info` to PF implementations for reset, initialization, VLAN/MAC/LPORT programming, switch-manager TLV messages, SR-IOV resource assignment, VF mailbox policy, statistics, DMA masking, and fault capture.

## Important APIs/Data Structures
- `fm10k_pf_info`, `mac_ops_pf`, and `iov_ops_pf` are the exported operation tables consumed after invariant discovery.
- Public PF helpers include `fm10k_glort_valid_pf`, `fm10k_queues_per_pool`, `fm10k_vf_queue_index`, `fm10k_iov_select_vid`, `fm10k_iov_msg_msix_pf`, `fm10k_iov_msg_lport_state_pf`, `fm10k_msg_lport_map_pf`, and `fm10k_msg_err_pf`.
- TLV attribute tables `fm10k_lport_map_msg_attr`, `fm10k_update_pvid_msg_attr`, and `fm10k_err_msg_attr` define switch-manager message schemas.
- PF/VF policy state flows through `struct fm10k_hw`, `struct fm10k_vf_info`, `struct fm10k_dglort_cfg`, `struct fm10k_fault`, and Switch API summary structures from `fm10k_pf.h`.

## Control Flow
- `fm10k_get_invariants_pf()` first applies generic invariants and initializes the switch-manager mailbox with `fm10k_msg_data_pf`; the exported `fm10k_pf_info` then supplies PF MAC and IOV ops.
- Reset disables interrupts, remaps VF queues to queue 0, disables all queues, checks DMA activity, asserts `FM10K_DMA_CTRL_DATAPATH_RESET`, and verifies `FM10K_IP_NOTINRESET`.
- Initialization programs DGLORT defaults, interrupt-moderator chains, queue descriptor-cache layout, TPH controls, TSO flags, DMA enable bits, PF queue limits, and available VF count based on ARI hierarchy support.
- Address and port control paths validate GLORT/VLAN/MAC input, build TLV messages with `fm10k_tlv_msg_init()` and attribute helpers, and enqueue them through the relevant mailbox.
- SR-IOV setup assigns queue and interrupt ranges per pool, initializes VF traffic-class rate limiters, maps queue tables, handles VF FLR resets, passes default MAC/VLAN and ITR scale through mailbox or queue registers, and updates VF lport mode state.
- Incoming switch-manager TLVs update `hw->mac.dglort_map`, `hw->mac.default_vid`, or `hw->swapi` table status. Statistics paths rebase and aggregate global and per-queue counters around a PF-ID canary read.

## Dependencies
- Includes `fm10k_pf.h` and `fm10k_vf.h`, which pull in common hardware, mailbox, TLV, and type declarations.
- Uses register constants and bit fields from `fm10k_type.h`, TLV helpers from `fm10k_tlv.*`, mailbox `enqueue_tx`/disconnect operations, and generic FM10K helpers such as queue disable, bus info, host state, and stats helpers.
- Uses Linux helpers including `FIELD_GET`, `FIELD_PREP`, `BIT`, Ethernet address validators, `udelay`, and `usleep_range`.

## Integration Points
- The PCI/device layer selects `fm10k_pf_info` for PF devices and invokes the operation tables during probe, reset, open/close, mailbox service, SR-IOV setup, statistics collection, and fault handling.
- PF-to-switch integration is TLV mailbox based for MAC forwarding rules, multicast mode, logical-port create/delete, lport-map requests, PVID updates, and SW API error accounting.
- PF-to-VF integration uses `struct fm10k_vf_info` mailboxes and shared VF message IDs from `fm10k_vf.h`; several handlers rely on `vf_info->mbx` being the first field.

## Risks
- Queue, vector, and pool math is hardware-specific; off-by-one errors in `fm10k_vf_queue_index`, qmap stride, or ITR chain updates can expose PF queues to VFs or strand interrupts.
- The fallback MAC/VLAN path temporarily remaps VF queue 0 and writes address data into base-address registers, so ordering and DMA-disable timeout handling are sensitive.
- GLORT and VLAN validation protects switch-manager requests; relaxing it could push invalid forwarding or lport state into firmware.
- TLV handler dispatch assumes sorted message-data tables and matching attribute IDs.
- Statistics use an ID canary to avoid reset races; changes that remove this guard may mix pre-reset and post-reset counter bases.

## Test/Build Signals
- Build coverage comes from `fm10k_pf.c` compiling with `fm10k_pf_info`, `mac_ops_pf`, `iov_ops_pf`, and TLV message tables referenced by other FM10K units.
- Runtime signals include successful PF reset/init, DGLORT map reception, lport create/delete replies, VF FLR recovery, VF MAC/VLAN assignment, SW API error table updates, and nonzero PF/VF queue stats.
- Failure signals include `FM10K_ERR_DMA_PENDING`, `FM10K_ERR_RESET_FAILED`, `FM10K_ERR_PARAM`, mailbox enqueue failures, invalid MAC reads from SM area, and SW API status captured in `hw->swapi.status`.
