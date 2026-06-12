# Research: sources/linux/include/uapi/scsi/fc/fc_fs.h

## Purpose
This header defines Fibre Channel Framing and Signalling (FC-FS) UAPI constants and payload layouts. It gives userspace and kernel code a common view of FC frame headers, routing-control values, well-known fabric IDs, frame types, exchange IDs, frame-control bits, and basic reject/accept payloads.

## Important APIs and Data Structures
The central structure is `struct fc_frame_header`, a 24-byte FC frame header containing routing control, destination/source IDs, frame type, frame-control bytes, sequence identifiers, exchange IDs, and parameter/offset. Key constants include `FC_FRAME_HEADER_LEN`, `FC_MAX_PAYLOAD`, `FC_MIN_MAX_PAYLOAD`, `FC_MAX_FRAME`, and default timeout values `FC_DEF_E_D_TOV` and `FC_DEF_R_A_TOV`.

Enums and macros define `enum fc_rctl`, `FC_RCTL_NAMES_INIT`, `enum fc_well_known_fid`, fabric ID byte indices, `enum fc_fh_type`, `FC_TYPE_NAMES_INIT`, exchange ID bounds, and `FC_FC_*` frame-control bits. Basic link service payloads include `struct fc_ba_acc`, `struct fc_ba_rjt`, `enum fc_ba_rjt_reason`, `enum fc_ba_rjt_explan`, `struct fc_pf_rjt`, and `enum fc_pf_rjt_reason`.

## Control Flow
There are no functions. Consumers parse an FC frame by first reading `fc_frame_header`, dispatching on `fh_r_ctl` and `fh_type`, then decoding the following payload according to the routing/type combination. Basic abort handling uses BA_ACC or BA_RJT payloads, while link-control reject handling uses P_RJT/F_RJT reason fields.

## Dependencies
The file includes `linux/types.h` for fixed-width and big-endian UAPI types. It is a foundational dependency for FC ELS, CT, name-server, and BSG interfaces that need FC type, payload size, timeout, and addressing constants.

## Integration Points
`fc_els.h` uses its payload-size constants for login service parameters. `scsi_bsg_fc.h` carries ELS and CT payloads whose frame routing and response status depend on these definitions. FC host drivers and diagnostic tools use `FC_RCTL_NAMES_INIT` and `FC_TYPE_NAMES_INIT` for human-readable decode tables.

## Risks
The frame header is protocol ABI and must remain 24 bytes. The three-byte fabric ID arrays are big-endian byte fields rather than native integers, so callers must not cast them to host-endian integers. Bit flags in `fh_f_ctl` are represented as integer constants for a 24-bit field stored in bytes, so helpers need explicit packing/unpacking. The source also repeats the `FC_FC_ACK_N` macro definition, which is harmless if identical but a warning signal for generated or edited copies.

## Test and Build Signals
Build checks should include `sizeof(struct fc_frame_header) == FC_FRAME_HEADER_LEN`, include-ability from userspace, and no macro redefinition warnings under strict flags. Protocol tests should decode representative ELS, FCP, CT, BLS, and NVME-over-FC frames and verify routing/type names and reject reasons.
