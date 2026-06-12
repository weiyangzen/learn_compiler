# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_dcb.h

## Purpose
`i40e_dcb.h` is the public DCB support header for the i40e driver. It defines LLDP/DCBX status values, IEEE 802.1Qaz and CEE TLV constants, packed wire-format structures, packet-buffer sizing constants, DCB hardware programming constants, and prototypes for the DCB configuration and hardware programming routines implemented in `i40e_dcb.c`.

## Important APIs and Data Structures
- LLDP/DCBX constants include DCBX status values, TLV type IDs, IEEE and CEE OUIs/subtypes, TLV length and bit masks, default software DCB values, and NVM offsets for LLDP admin status.
- Packed wire structures are `struct i40e_lldp_org_tlv`, `struct i40e_cee_tlv_hdr`, `struct i40e_cee_ctrl_tlv`, `struct i40e_cee_feat_tlv`, and `struct i40e_cee_app_prio`.
- `enum i40e_get_fw_lldp_status_resp` abstracts firmware LLDP agent state as enabled or disabled.
- `struct i40e_rx_pb_config` carries calculated packet-buffer shared/dedicated pool sizes, high/low watermarks, and per-TC thresholds.
- `enum i40e_dcb_arbiter_mode` names strict-priority versus round-robin arbiter modes.
- Function prototypes expose software DCBX parsing/serialization, firmware DCB retrieval/init/set, LLDP status querying, NVM LLDP reading, and Rx/PFC/ETS packet-buffer hardware programming helpers.

## Control Flow
- This header has no executable control flow beyond `I40E_STD_DV_TC`, a static inline wrapper around `I40E_DV_TC` plus max-frame conversion.
- The constants organize the control flow in `i40e_dcb.c`: TLV type/subtype masks drive parser dispatch, TLV ID constants drive LLDP MIB construction, and packet-buffer constants drive watermark calculations.
- The declared APIs form a sequence: initialize/read DCB state, parse or generate LLDP MIBs, set local MIBs through firmware, then program hardware registers for the resolved traffic-class model.

## Dependencies
- Includes `i40e_type.h`, which supplies core i40e hardware types and DCBX structures such as `struct i40e_hw` and `struct i40e_dcbx_config`.
- Uses kernel types and macros indirectly through included driver headers, including `u8`, `u16`, `u32`, `BIT`, and endian-annotated integer types.
- Function prototypes depend on register definitions and AdminQ/NVM helpers implemented elsewhere, but this header intentionally keeps only declarations.

## Integration Points
- Included by `i40e_dcb.c` for definitions and prototypes.
- Included by other driver modules that need to initialize DCB, query firmware LLDP status, configure DCB hardware, or read LLDP NVM state.
- The packed TLV structures are shared contracts between firmware LLDP data, AdminQ buffers, and software DCB serialization.
- Packet-buffer and delay constants encode hardware-specific assumptions that are consumed by DCB hardware configuration code.

## Risks
- The packed LLDP/CEE structures include flexible one-byte payload tails; users must size and bounds-check backing buffers correctly.
- Bit masks and shifts directly encode wire and register formats, so small mistakes can corrupt DCB negotiation or hardware programming.
- Several timing constants explicitly cover 10G-oriented calculations, with comments noting missing delay data for other link speeds.
- Public prototypes expose raw pointers for arrays such as `prio_tc`, `bw_share`, `mode`, `prio_type`, and `mfs_tc`; callers must provide at least `I40E_MAX_TRAFFIC_CLASS` or `I40E_MAX_USER_PRIORITY` entries as expected by the implementation.

## Test/Build Signals
- Header consistency is checked by compiling all i40e objects that include it; missing type definitions or prototype drift will be caught at build time.
- Runtime validation should focus on DCB TLV parser/generator round trips, packet-buffer calculations, and register helper behavior using representative traffic-class/PFC configurations.
- Static analysis should pay attention to packed structure casts, endian fields, and callers of array-pointer APIs.
