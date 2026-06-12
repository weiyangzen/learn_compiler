# Research: sources/linux/drivers/scsi/libfc/fc_encode.h

## Purpose
Provides inline builders for libfc ELS, name-server CT, and FDMI management-service request payloads.

## Important APIs/Data Structures
Defines `FC_FCTL_REQ`, `FC_FCTL_RESP`, `struct fc_ns_rft`, and `struct fc_ct_req`. Important helpers include `fc_adisc_fill`, `fc_ct_hdr_fill`, `fc_ct_ns_fill`, `fc_ct_ms_fill_attr`, `fc_ct_ms_fill`, `fc_ct_fill`, and ELS builders for PLOGI, FLOGI, FDISC, LOGO, RTV, REC, PRLI, and SCR.

## Control Flow
Callers allocate an FC frame with enough payload space and call either `fc_els_fill` or `fc_ct_fill`. ELS fill dispatches by ELS opcode and writes protocol-specific payloads from local-port WWNs, IDs, service parameters, and exchange IDs. CT fill selects management service or directory service by destination, writes the CT header, and populates name-server or FDMI attributes before returning the FC header R_CTL/type to use.

## Dependencies
Depends on Fibre Channel protocol headers, libfc frame accessors, local port fields, FC host transport attributes, Linux unaligned endian helpers, `init_utsname`, and string-copy helpers.

## Integration Points
Included by `fc_elsct.c` and other libfc code that needs request payload encoding. It centralizes wire-format construction for name-server registration/discovery, FDMI registration/removal, login/logout, PRLI, REC, and RSCN registration.

## Risks
Most helpers assume the frame has sufficient contiguous payload space; incorrect allocation sizes can corrupt payloads. FDMI attribute length arithmetic is large and version-dependent. Endian and 24-bit FC_ID encoding must remain exact. Unsupported opcodes return `-EINVAL` and require callers to free or stop using the frame.

## Test/Build Signals
Compile with libfc and Fibre Channel transport headers. Validate payload lengths and endian fields for every supported ELS, name-server CT opcode, FDMI v1/v2 RHBA/RPA, deletion requests, symbolic-name truncation/padding, and error returns for unsupported opcodes.
