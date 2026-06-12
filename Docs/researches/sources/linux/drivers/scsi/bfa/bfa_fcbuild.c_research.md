# Research: sources/linux/drivers/scsi/bfa/bfa_fcbuild.c

## Purpose

`bfa_fcbuild.c` implements Fibre Channel frame construction and selected response parsing for ELS, BLS, generic services, name-server, FDMI, management server, RNID, RPSC, PRLI/PLOGI/ADISC/LOGO/PRLO/TPRLO, and related link-service flows. It turns the passive protocol layouts in `bfa_fc.h` into initialized frame headers and payloads ready for transmission by upper BFA/FCS modules.

## Important APIs/Data Structures

- Static templates include `fc_els_req_tmpl`, `fc_els_rsp_tmpl`, `fc_bls_req_tmpl`, `fc_bls_rsp_tmpl`, `ba_acc_tmpl`, `plogi_tmpl`, `prli_tmpl`, `rrq_tmpl`, and `fcp_fchs_tmpl`.
- `fcbuild_init` initializes all templates with routing/category/type/frame-control bits, default exchange IDs, PLOGI service parameters, PRLI defaults, RRQ ELS code, and FCP command header defaults.
- Header builders include `fc_els_req_build`, static `fc_els_rsp_build`, static `fc_bls_rsp_build`, `fc_gs_fchdr_build`, `fc_gsresp_fchdr_build`, and CT header helpers for name server, FDMI, and management server.
- Login and process-login APIs include `fc_flogi_acc_build`, `fc_plogi_build`, `fc_plogi_acc_build`, `fc_plogi_parse`, `fc_prli_build`, `fc_prli_acc_build`, and `fc_prli_rsp_parse`.
- Link-service APIs include `fc_logo_build`, `fc_logo_acc_build`, `fc_adisc_build`, `fc_adisc_acc_build`, `fc_adisc_rsp_parse`, `fc_ls_rjt_build`, `fc_ls_acc_build`, `fc_ba_acc_build`, `fc_logout_params_pages`, `fc_prlo_acc_build`, `fc_tprlo_build` declaration in header but no implementation in this file segment, `fc_rnid_acc_build`, `fc_rpsc2_build`, and `fc_rpsc_acc_build`.
- Name-server and management-server APIs include `fc_gidpn_build`, `fc_gpnid_build`, `fc_gs_rjt_build`, `fc_scr_build`, `fc_rftid_build`, `fc_rffid_build`, `fc_rspnid_build`, `fc_rsnn_nn_build`, `fc_gid_ft_build`, `fc_rnnid_build`, `fc_fdmi_reqhdr_build`, `fc_get_fc4type_bitmask`, `fc_gmal_req_build`, and `fc_gfn_req_build`.

## Control Flow

Callers must invoke `fcbuild_init` before using builders that copy static templates. Frame builders then follow a common pattern:

1. Copy or clear an FC header template.
2. Set destination ID, source ID, and exchange ID.
3. Clear or copy a payload template.
4. Set the ELS/CT command code and command-specific fields.
5. Convert multi-byte wire fields to big endian where required.
6. Return the payload length, usually excluding the FC header.

PLOGI and FLOGI accept builders share the internal `fc_plogi_x_build` path for PLOGI request/accept except FLOGI accept, which encodes BB_SCN into the common service parameter receive size field. ADISC request/accept share `fc_adisc_x_build`.

Parsing functions are lightweight validators. `fc_plogi_parse` checks class 3 validity and receive size range. `fc_prli_rsp_parse` verifies length, ACC command, acceptable response code, and target capability. `fc_adisc_rsp_parse` verifies length, ACC command, and port-name match.

Generic service builders route to well-known addresses such as `FC_NAME_SERVER`, `FC_MGMT_SERVER`, and `FC_FABRIC_CONTROLLER`, then write CT headers and request payloads.

## Dependencies

The file includes `bfad_drv.h` and `bfa_fcbuild.h`, which bring in FC protocol structures, BFA/FCS roles, speed/status definitions, endian helpers, string helpers, and kernel memory functions. It relies on `bfa_hton3b`, `cpu_to_be16`, `cpu_to_be32`, `be16_to_cpu`, `strscpy`, `strlen`, `memcpy`, and `memset`.

## Integration Points

Upper FCS modules use this file to build frames for login, discovery, name-server registration/query, FDMI, SCR registration, link-service accepts/rejects, and management requests. The returned payload lengths feed transmit/exchange code. The parse functions provide first-line validation before state machines accept login/process-login/address-discovery responses.

The builders depend directly on the wire structures in `bfa_fc.h` and on `enum bfa_lport_role` from `bfa_defs_fcs.h`. Speed conversion helpers are declared inline in `bfa_fcbuild.h` and complement RPSC builders here.

## Risks

- Static templates are zero-initialized globals but require `fcbuild_init` to set meaningful defaults. Missing initialization would create malformed frames.
- Several builders accept `u16 ox_id` but internal helpers sometimes type it as `__be16`; most request paths call `cpu_to_be16`, while response paths assume already encoded values. Callers must match this convention.
- 24-bit FC IDs use `bfa_hton3b` in some paths but not all, reflecting existing caller conventions. Incorrect byte order would misroute frames.
- Variable-length builders such as `fc_rpsc2_build`, `fc_prlo_acc_build`, and string registration builders assume the caller allocated enough payload space.
- `fc_adisc_rsp_parse` ignores the `node_name` argument and only validates port name.
- `fc_prli_acc_build` takes a role argument but unconditionally sets initiator service parameters in this code.
- `fc_get_fc4type_bitmask` has a TODO for bitmask size validation and writes into the caller-provided buffer by computed index.

## Test/Build Signals

Build signals include clean linkage for all prototypes declared in `bfa_fcbuild.h`; if a declared function is missing from this translation unit, it may be implemented elsewhere or produce a link failure depending on configuration. Runtime tests should initialize templates, build representative PLOGI/FLOGI/PRLI/ADISC/LOGO/BA_ACC/SCR/name-server/FDMI/GMAL/GFN/RPSC frames, and compare byte-level fields against expected FC wire encodings. Negative parse tests should cover short lengths, non-ACC responses, invalid PRLI response codes, invalid class 3 parameters, and mismatched ADISC WWNs.

