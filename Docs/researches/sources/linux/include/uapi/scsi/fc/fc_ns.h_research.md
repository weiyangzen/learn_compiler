# Research: sources/linux/include/uapi/scsi/fc/fc_ns.h

## Purpose
This header defines Fibre Channel Name Server (dNS) request and response payloads used over FC Common Transport. It supports querying and registering port IDs, port names, node names, FC-4 types, symbolic names, and FC-4 feature bits.

## Important APIs and Data Structures
The command namespace is `enum fc_ns_req`, with common name-server subtype `FC_NS_SUBTYPE`. Port classes are defined by `enum fc_ns_pt`. Basic objects include `struct fc_ns_pt_obj`, `struct fc_ns_fid`, `FC_NS_FID_LAST`, `struct fc_ns_fts`, and `struct fc_ns_ff`.

Request/response structures include `fc_ns_gid_pt`, `fc_ns_gid_ft`, `fc_gpn_ft_resp`, `fc_ns_gid_pn`, `fc_gid_pn_resp`, `fc_gspn_resp`, `fc_ns_rft_id`, `fc_ns_rn_id`, `fc_ns_rsnn`, `fc_ns_rspn`, and `fc_ns_rff_id`. Several registration structures are packed and/or contain flexible trailing names.

## Control Flow
There are no functions. Name-service flow is encoded as CT command selection plus a command-specific payload: a caller sends a GID/GPN/GSPN query or an RPN/RNN/RFT/RFF registration, then decodes either an FC-CT accept payload or reject details. Multi-object responses use `fp_flags` and `FC_NS_FID_LAST` to mark the final item.

## Dependencies
It includes `linux/types.h` and is intended to be paired with `fc_gs.h` for CT headers and `fc_fs.h` for FC type/addressing context. Endian-specific scalar fields use `__be32` and `__be64`.

## Integration Points
FC host discovery, fabric login, and remote-port enumeration use these payloads to discover targets and register local capabilities. BSG CT paths in `scsi_bsg_fc.h` can carry these structures between userspace tools and host adapters. The `FC_NS_TYPES` bitmap aligns with FC-4 type values such as FCP and NVMe-over-FC from `fc_fs.h`.

## Risks
Variable-length symbolic names require strict bounds checks against CT payload size. Bitmap semantics are protocol-defined, so consumers must treat the fields as big-endian words, not native bit arrays. Packed structures may be unaligned on some architectures, so direct dereference outside safe copy buffers can be risky.

## Test and Build Signals
Compile checks should include packed/flexible structures from userspace and kernel contexts. Behavioral tests should cover GID_FT/GPN_FT multi-entry replies, last-object flags, registration payload encoding, and unknown command preservation for omitted FC-GS operations.
