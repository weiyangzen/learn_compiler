# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_pf.h

## Purpose
PF-facing FM10K interface header. It declares PF helper entry points, switch-manager TLV message and attribute IDs, packed TLV payload structures, handler-table macros, PF-side VF mailbox handlers, and the exported `fm10k_pf_info` descriptor.

## Important APIs/Data Structures
- Declared helpers: `fm10k_glort_valid_pf`, `fm10k_queues_per_pool`, `fm10k_vf_queue_index`, `fm10k_iov_select_vid`, `fm10k_iov_msg_msix_pf`, and `fm10k_iov_msg_lport_state_pf`.
- `enum fm10k_pf_tlv_msg_id_v1` names PF/Switch API messages for xcast mode, MAC forwarding updates, lport map/create/delete, config, PVID update, and flow table operations.
- `enum fm10k_pf_tlv_attr_id_v1` names TLV attributes for error, lport map, xcast mode, MAC/VLAN/config/flow updates, port, and PVID.
- Packed `struct fm10k_mac_update`, `struct fm10k_global_table_data`, and `struct fm10k_swapi_error` are overlaid directly on little-endian TLV payloads.
- Handler macros `FM10K_PF_MSG_LPORT_MAP_HANDLER`, `FM10K_PF_MSG_UPDATE_PVID_HANDLER`, and `FM10K_PF_MSG_ERR_HANDLER` build `struct fm10k_msg_data` entries.

## Control Flow
- This header has no runtime flow by itself. It establishes the IDs and payload layouts that `fm10k_pf.c` uses when constructing outgoing TLVs and parsing incoming switch-manager replies.
- Handler macros connect message IDs to attribute tables and callback functions for the mailbox parser.

## Dependencies
- Includes `fm10k_type.h` for `struct fm10k_hw`, `struct fm10k_vf_info`, TLV types, endian types, and hardware constants.
- Includes `fm10k_common.h` for shared FM10K helper declarations used by PF code.
- Depends on 4-byte alignment and packed layout because the structures are serialized directly into TLV messages.

## Integration Points
- Consumed by PF implementation and any FM10K code that needs PF lport, queue, VF, or message helper declarations.
- Bridges the generic TLV parser contract from `fm10k_tlv.h` to switch-manager-specific message semantics.
- Exposes `fm10k_pf_info` for hardware-type selection.

## Risks
- Changing enum values breaks mailbox ABI compatibility with the switch manager.
- Reordering or changing packed payload fields can corrupt little-endian TLV serialization.
- The error-handler macro assumes message enum names match `FM10K_PF_MSG_ID_<name>`.
- Attribute arrays referenced as externs must stay sorted by ID for the TLV parser search logic.

## Test/Build Signals
- Compile signals include successful references from `fm10k_pf.c` to all extern attribute arrays and handlers.
- Runtime signals are indirect: switch-manager lport-map, PVID, MAC forwarding, and error replies must parse into the expected structures and update PF state.
