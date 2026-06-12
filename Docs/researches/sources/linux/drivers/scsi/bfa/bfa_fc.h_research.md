# Research: sources/linux/drivers/scsi/bfa/bfa_fc.h

## Purpose

`bfa_fc.h` defines Fibre Channel wire-format constants and structures used by the BFA driver. It covers FC frame headers, routing/category/type/control fields, well-known addresses, ELS payloads, login/service parameters, BLS payloads, RSCN/RNID/RPSC structures, FC classes, virtual fabric tagging, FCP command/response IUs, CT headers, name-server requests/responses, management server requests, and FDMI records.

The file is a protocol layout header. Active construction and parsing of many records is implemented in `bfa_fcbuild.c`.

## Important APIs/Data Structures

- `wwn_t` is a 64-bit WWN type; `mac_t` wraps a six-byte MAC.
- `struct fchs_s` is the Fibre Channel header with routing, category, destination/source IDs, type, frame control, sequence fields, exchange IDs, and relative offset.
- FC constants include routing codes, category codes, FC-4 type values, frame-control bits, well-known addresses, PID field masks, and timeout defaults.
- ELS payloads include `struct fc_els_cmd_s`, `struct fc_logi_s`, `struct fc_logo_s`, `struct fc_adisc_s`, `struct fc_res_s`, `struct fc_rec_s`, `struct fc_prli_s`, `struct fc_prlo_s`, `struct fc_scr_s`, `struct fc_ls_rjt_s`, `struct fc_rrq_s`, `struct fc_tprlo_s`, `struct fc_rscn_pl_s`, `struct fc_rnid_cmd_s`, and `struct fc_rnid_acc_s`.
- BLS payloads include `struct fc_ba_acc_s` and `struct fc_ba_rjt_s`.
- RPSC/RPSC2 structures describe speed capability/operational speed requests and responses.
- `enum fc_cos` and `struct fc_symname_s` define class of service and symbolic names.
- `struct fc_vft_s` defines the virtual fabric tagging header.
- FCP definitions include `struct fcp_cmnd_s`, CDB/LUN constants, `enum fcp_iodir`, task-management flags, residue flags, `struct fcp_resp_s`, and helpers for CDB length, FCP_DL, response info, and sense info.
- CT/name-server/management definitions include `struct ct_hdr_s`, CT command/response/reason constants, GS name-server command structures, GMAL/GFN records, and FDMI attribute/registration records.

## Control Flow

This header has no executable control flow beyond small pointer/length macros:

- `FC_GET_DOMAIN`, `FC_GET_AREA`, `FC_GET_PORT`, and `FC_DOMAIN_CTRLR` derive FC addressing components.
- `fcp_cmnd_cdb_len` and `fcp_cmnd_fcpdl` compute variable FCP command layout locations.
- `fcp_snslen`, `fcp_rsplen`, `fcp_rspinfo`, and `fcp_snsinfo` interpret optional FCP response information following a response header.

The practical control flow is in consumers: builders fill these structures before transmit, parsers validate them after receive, and management modules interpret CT and FDMI payloads.

## Dependencies

The header includes `bfad_drv.h`, which supplies kernel integer types, endian annotations, `BIT`, and `struct scsi_lun`. The file uses `#pragma pack(1)` across protocol records to match FC wire layout. Many structures use endian-sensitive bitfields guarded by `__BIG_ENDIAN`.

## Integration Points

`bfa_defs.h`, `bfa_defs_fcs.h`, `bfa_defs_svc.h`, and `bfa_fcbuild.h` include this file. `bfa_fcbuild.c` copies templates of `struct fchs_s`, `struct fc_logi_s`, `struct fc_prli_s`, and other payloads from these definitions. FCP IO modules use the FCP command and response helpers to interpret SCSI-over-FC payloads. Name-server, FDMI, RNID, RPSC, SCR, PLOGI/FLOGI/PRLI/ADISC/LOGO, and RSCN flows depend on these records.

## Risks

- Bitfield layout is compiler- and endian-sensitive. The file explicitly branches for some fields, but any new bitfield must preserve wire order.
- Packed structures can cause unaligned access on architectures that require care.
- Several payloads use flexible or one-element tail arrays (`event[]`, `[1]`, `value[]`); callers must allocate enough backing memory and compute lengths correctly.
- 24-bit FC IDs are stored inside 32-bit fields. Callers must consistently use the same byte order conventions and `bfa_hton3b` where needed.
- Some constants are duplicated, such as RNID associated type definitions appearing twice.
- Helpers such as `fcp_snsinfo` trust validity bits and lengths; malformed firmware or wire data can cause out-of-bounds parsing if callers do not validate total frame length first.

## Test/Build Signals

Build signals include correct compilation of packed bitfield records on supported endian configurations and no type conflicts with SCSI/kernel headers. Runtime validation should cover PLOGI/FLOGI/PRLI/ADISC/LOGO, CT name-server requests, RPSC speed reporting, FCP command/response parsing, and FDMI registration payload lengths. Protocol tests should assert expected byte layouts for representative frames, especially FC header fields, 24-bit IDs, exchange IDs, and variable-length CT/FDMI payloads.

