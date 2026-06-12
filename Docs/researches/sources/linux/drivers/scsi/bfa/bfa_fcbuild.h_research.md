# Research: sources/linux/drivers/scsi/bfa/bfa_fcbuild.h

## Purpose

`bfa_fcbuild.h` declares the Fibre Channel frame builder and parser interface implemented by `bfa_fcbuild.c`. It also provides small utility helpers for WWN comparison, alignment, CT response payload length, and conversion between BFA port speeds and RPSC wire speed values.

This is the public contract used by FCS/link-service code that needs to construct or validate FC frames without knowing the internal static templates used by the implementation.

## Important APIs/Data Structures

- `wwn_is_equal` compares two `wwn_t` values with `memcmp`.
- `fc_roundup` rounds a length up to a specified power-of-two-style size.
- `fc_get_ctresp_pyld_len` returns CT payload length after subtracting `struct ct_hdr_s`.
- `fc_rpsc_operspeed_to_bfa_speed` maps RPSC operational speed constants to `enum bfa_port_speed`.
- `fc_bfa_speed_to_rpsc_operspeed` maps BFA port speed values to RPSC operational speed constants.
- `enum fc_parse_status` defines parser outcomes such as OK, failure, busy, invalid length, invalid accept, WWN mismatch, invalid receive size, not FCP, and invalid process associator flags.
- `struct fc_templates_s` groups representative FC header, BLS header, PLOGI, and RRQ template structures.
- Builder declarations cover FLOGI/PLOGI, RSPN_ID, RSNN_NN, RFT_ID, RFF_ID, GID_PN, GPN_ID, GS reject, SCR, ADISC, LS_RJT, LS_ACC, PRLI, RNID accept, RPSC2, RPSC accept, GID_FT, RNN_ID, LOGO, FDMI, GMAL, GFN, ELS request headers, BA_ACC, PRLO accept, and TPRLO.
- Parser declarations cover PLOGI, ADISC responses, PRLI responses, logout parameter page counting, and FC4 type bitmask generation.

## Control Flow

Consumers normally call `fcbuild_init` during module setup to initialize static templates in the C file. Later, a state machine or exchange allocator obtains a payload buffer, calls a builder with source/destination IDs, exchange ID, names, role, speed, or command-specific arguments, and uses the returned length to transmit the frame.

For receive-side validation, callers pass parsed payload pointers and lengths to `fc_plogi_parse`, `fc_adisc_rsp_parse`, or `fc_prli_rsp_parse`. The parser returns an `enum fc_parse_status` rather than a BFA status, keeping protocol parse outcomes distinct from adapter operation status.

Speed conversion helpers are inline switch statements used around RPSC request/response handling and port attribute reporting.

## Dependencies

The header includes `bfad_drv.h`, `bfa_fc.h`, and `bfa_defs_fcs.h`. It depends on protocol structures from `bfa_fc.h`, `enum bfa_port_speed` from service/adapter definitions, and `enum bfa_lport_role` from FCS definitions. It also relies on kernel memory/string declarations through the driver header.

## Integration Points

`bfa_fcbuild.c` implements these declarations. FCS modules integrate through this header to build ELS, BLS, CT, FDMI, and management-server frames. The header connects lower FC wire definitions with higher FCS state machines by accepting lport roles, WWNs, FC IDs, speed values, and payload buffers supplied by exchange code.

The conversion helpers integrate RPSC wire encodings with management-visible `bfa_port_speed` values used in `bfa_defs.h` and `bfa_defs_svc.h`.

## Risks

- `wwn_is_equal` takes macro arguments by address. Passing expressions with side effects or non-lvalues would fail or behave unexpectedly.
- `fc_roundup` assumes `_s` is suitable for bitmask rounding, typically a power of two.
- `fc_get_ctresp_pyld_len` blindly subtracts the CT header size; callers must ensure `resp_len` is at least `sizeof(struct ct_hdr_s)`.
- Several function prototypes use `u16` or `__be16` for exchange IDs inconsistently. Callers must follow each builder's expected endian convention.
- Prototypes for variable-length builders do not carry buffer capacity, so allocation safety is the caller's responsibility.
- The header declares `fc_tprlo_build`; if no implementation is linked in the configured build, that is a link-time failure when referenced.

## Test/Build Signals

Build signals include matching prototypes with `bfa_fcbuild.c`, no missing dependency types from `bfa_fc.h` and `bfa_defs_fcs.h`, and clean linkage for all referenced builders. Runtime validation should cover speed conversion round trips, CT payload length guard handling in callers, builder length returns, and parser status mapping in FCS state machines. Frame-level tests should initialize builders once and verify constructed byte fields for each declared major frame type.

