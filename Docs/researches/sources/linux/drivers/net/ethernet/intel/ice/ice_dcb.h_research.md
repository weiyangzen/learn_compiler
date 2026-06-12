# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_dcb.h

## Purpose

`ice_dcb.h` defines the firmware-facing DCB/DCBX constants, LLDP TLV encodings, IEEE/CEE/DSCP organization-specific TLV layouts, and public prototypes for the DCB AQ/MIB conversion layer implemented in `ice_dcb.c`.

## Important APIs and Data Structures

- DCBX status constants: `ICE_DCBX_STATUS_NOT_STARTED`, `IN_PROGRESS`, `DONE`, and `DIS`.
- TLV constants cover LLDP type/length fields, IEEE 802.1Qaz OUI/subtypes, CEE OUI/subtypes, DSCP OUI/subtypes, TLV lengths, and bit masks/shifts for ETS, PFC, and APP fields.
- Packed structures define wire formats: `struct ice_lldp_org_tlv`, `struct ice_cee_tlv_hdr`, `struct ice_cee_ctrl_tlv`, `struct ice_cee_feat_tlv`, and `struct ice_cee_app_prio`.
- Public prototypes include `ice_aq_get_dcb_cfg()`, `ice_get_dcb_cfg()`, `ice_set_dcb_cfg()`, `ice_get_dcb_cfg_from_mib_change()`, `ice_init_dcb()`, `ice_query_port_ets()`, `ice_aq_set_pfc_mode()`, and `ice_cfg_lldp_mib_change()`.
- Under `CONFIG_DCB`, LLDP agent control prototypes are active; otherwise inline stubs return success or disabled status.

## Control Flow

The header itself has no executable control flow beyond `CONFIG_DCB` inline stubs. The constants drive the parsing and generation switch statements in `ice_dcb.c`: LLDP organization TLVs are identified by OUI/subtype, then converted into ETS, PFC, APP, or DSCP fields.

## Dependencies

- Includes `ice_type.h` for ICE hardware and DCB data types.
- Includes `<scsi/iscsi_proto.h>` for iSCSI protocol constants used by CEE DCB application handling.
- Uses kernel packed struct annotations, endian integer types, and bit macros.

## Integration Points

- `ice_dcb.c` consumes nearly all TLV and bitfield constants from this header.
- `ice_dcb_lib.c` and `ice_dcb_nl.c` include this header to access DCB firmware APIs and mode constants.
- Non-DCB builds rely on the inline stubs to let broader driver code compile while disabling LLDP/DCBX control behavior.

## Risks

- These constants encode wire protocol details; incorrect shifts, lengths, or OUIs will silently corrupt DCB negotiation or firmware MIB programming.
- Packed structures map directly onto network byte-order data and require correct endian conversion by users.
- Stub behavior under `!CONFIG_DCB` returns success for some LLDP operations, so callers must separately check DCB capability or flags when behavior matters.

## Test and Build Signals

- Build coverage should include both `CONFIG_DCB=y` and `CONFIG_DCB=n` to validate prototypes and stubs.
- Runtime validation is indirect through successful LLDP MIB parsing, DCB config set/get, and DCBX mode negotiation.
- Protocol conformance tests should verify TLV lengths and field masks against IEEE/CEE/DSCP expectations.
