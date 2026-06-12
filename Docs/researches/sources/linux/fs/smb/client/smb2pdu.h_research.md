# Research: sources/linux/fs/smb/client/smb2pdu.h

## Purpose
`smb2pdu.h` defines auxiliary SMB2/SMB3 wire-format structures and constants used by the SMB client PDU implementation. It focuses on transform headers, SMB Direct crypto descriptors, symlink and error contexts, create contexts, IOCTL/query-directory vector sizing, POSIX extension payloads, WSL EA names, and response-size limits.

## Important APIs/Data Structures
- Size constants include `SMB2_TRANSFORM_HEADER_SIZE`, `MAX_SMB2_HDR_SIZE`, `SMB2_READWRITE_PDU_HEADER_SIZE`, `SMB2_CREATE_IOV_SIZE`, `MAX_SMB2_CREATE_RESPONSE_SIZE`, `SMB2_IOCTL_IOV_SIZE`, and `SMB2_QUERY_DIRECTORY_IOV_SIZE`.
- RDMA transform definitions include `struct smb2_rdma_transform`, `SMB2_RDMA_TRANSFORM_TYPE_ENCRYPTION`, `SMB2_RDMA_TRANSFORM_TYPE_SIGNING`, and `struct smb2_rdma_crypto_transform`.
- Error/symlink structures include `struct smb2_symlink_err_rsp`, `struct smb2_error_context_rsp`, `struct share_redirect_error_context_rsp`, and `struct move_dst_ipaddr`.
- Create-context payloads include `struct crt_twarp_ctxt`, `struct crt_query_id_ctxt`, `struct crt_sd_ctxt`, and `struct create_posix_rsp`.
- IOCTL and filesystem-control payloads include retrieval-pointer/refcount structures, DFS referral request, network resiliency request, and compression IOCTL input.
- Directory and POSIX data structures include `struct smb2_file_full_ea_info`, `struct smb2_file_reparse_point_info`, `struct smb2_file_id_information`, `struct smb2_file_id_extd_directory_info`, `struct smb2_posix_info`, and `struct smb2_posix_info_parsed`.
- WSL extended attribute names and sizes are centralized as `SMB2_WSL_XATTR_*` constants.

## Control Flow
This header has no executable control flow. It controls layout by defining packed or protocol-shaped structures that `smb2pdu.c` fills, parses, or uses for bounds calculations. The iov-size macros also shape how callers allocate `struct kvec` arrays before invoking SMB2 initializer functions.

## Dependencies
- It depends on SMB2 common definitions available through the surrounding CIFS/SMB include graph, including create contexts, SIDs, ACL structures, little-endian integer types, and SMB2 protocol constants.
- The RDMA transform fields align with SMB Direct read/write and transform behavior used by the SMB2 PDU and transport paths.

## Integration Points
- `smb2pdu.c` uses these definitions when building create contexts, parsing POSIX create/query-directory responses, handling IOCTL buffers, checking response sizes, and constructing RDMA crypto transform metadata.
- `smb2proto.h` exposes parser prototypes that use `struct smb2_posix_info_parsed` and related structures defined here.
- SMB Direct and encryption paths rely on the transform constants to identify signed/encrypted RDMA payload handling.

## Risks
- These structures mirror wire layout; padding, alignment, or endian mistakes would corrupt protocol messages.
- Size macros must stay synchronized with actual request/response structures or callers can under-allocate `kvec` arrays or reject valid responses.
- POSIX and WSL EA structures include variable-length data after fixed headers; users must validate bounds before dereferencing flexible payloads.

## Test/Build Signals
- Compile failures in SMB2 PDU code often indicate changed structure names, sizes, or missing protocol dependencies.
- Runtime validation should cover symlink errors, share redirect errors, POSIX directory info, WSL EA query responses, IOCTL output parsing, and RDMA transform cases.
- Static analysis should pay attention to structure packing assumptions, endian conversions, and flexible-array bounds.
