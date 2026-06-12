# Research: sources/linux/include/uapi/scsi/fc/fc_els.h

## Purpose
This UAPI header defines Fibre Channel Extended Link Service (ELS) payloads and constants shared by kernel FC transport code and userspace tools that construct, decode, or display FC link-service frames. It covers login/logout, process login, discovery, state-change notification, link diagnostics, FPIN, RDF, and EDC payload formats from the FC-LS family.

## Important APIs and Data Structures
The main command namespace is `enum fc_els_cmd`, with `FC_ELS_CMDS_INIT` for command-name decode tables. Generic accept/reject payloads are `struct fc_els_ls_acc` and `struct fc_els_ls_rjt`, with reject reason/explanation enums. TLV-style diagnostic payloads use `struct fc_tlv_desc`, `FC_TLV_DESC_LENGTH_FROM_SZ`, `FC_TLV_DESC_SZ_FROM_LENGTH`, and `fc_tlv_next_desc()`.

Login and service negotiation are represented by `struct fc_els_csp`, `struct fc_els_cssp`, `struct fc_els_flogi`, `struct fc_els_spp`, `struct fc_els_prli`, and `struct fc_els_prlo`. Discovery and maintenance payloads include `fc_els_adisc`, `fc_els_logo`, `fc_els_rtv(_acc)`, `fc_els_scr`, `fc_els_rscn(_page)`, `fc_els_rnid*`, `fc_els_rpl(_resp)`, `fc_els_rps(_resp)`, `fc_els_rls(_resp)`, and link incident records. Fabric performance and diagnostics are represented by FPIN event enums, descriptor structs such as `fc_fn_li_desc`, `fc_fn_deli_desc`, `fc_fn_peer_congn_desc`, `fc_fn_congn_desc`, registration descriptors, `fc_els_fpin`, `fc_els_rdf(_resp)`, and `fc_els_edc(_resp)`.

## Control Flow
The header has no runtime control flow except the inline TLV iterator. Protocol flow is encoded as frame-payload contracts: a consumer reads byte 0 as an ELS command, dispatches to the matching payload struct, then interprets LS_ACC/LS_RJT or command-specific response fields. Descriptor-list payloads carry a total descriptor length followed by one or more TLV descriptors, and users advance by converting `desc_len` from big-endian and adding the TLV header size.

## Dependencies
It includes `linux/types.h`, `asm/byteorder.h`, and `stddef` support for `offsetof`. It relies on FC frame size constants from the related FC headers, including `FC_MIN_MAX_PAYLOAD` and `FC_MAX_PAYLOAD`, and uses kernel UAPI annotations such as `__be16`, `__be32`, `__be64`, `__struct_group`, flexible arrays, packed attributes, and `_Static_assert`.

## Integration Points
This file integrates with FC BSG request payloads in `scsi_bsg_fc.h`, common frame definitions in `fc_fs.h`, and FC diagnostic/event consumers in libfc, host bus adapter drivers, and userspace FC tools. The ELS command values are the payload-level companion to FC frame type/routing fields and are commonly transported through ELS BSG paths.

## Risks
This is an ABI header: field order, packing, endianness, and flexible-array placement are compatibility-sensitive. TLV walking depends on validated descriptor lengths; malformed payloads can otherwise advance outside the received buffer. Several structures intentionally model variable-length payloads, so consumers must bounds-check against frame or BSG reply lengths. The listed source also shows duplicate member spelling in `struct fc_els_ls_rjt` (`er_reason` appears twice), which is a direct C compile risk if this copy is compiled as-is.

## Test and Build Signals
Useful validation includes compiling a small userspace TU that includes the header, checking expected offsets around flexible arrays and `__struct_group` assertions, and exercising decode paths with LS_ACC, LS_RJT, FPIN, RDF, and EDC samples. Kernel UAPI header-install checks should catch duplicate fields, missing dependencies, and accidental layout changes.
