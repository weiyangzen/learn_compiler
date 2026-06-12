# Research: sources/linux/include/uapi/scsi/fc/fc_gs.h

## Purpose
This header defines Fibre Channel Generic Services Common Transport (FC-GS/FC-CT) UAPI elements. It provides the common CT header and shared command, service type, reject reason, and explanation values for services such as directory/name service.

## Important APIs and Data Structures
`struct fc_ct_hdr` is the exported 16-byte CT preamble. It carries revision, original requester N_Port ID, service type/subtype/options, command or response code, maximum/residual size, and reject details. Constants and enums include `FC_CT_HDR_LEN`, `enum fc_ct_rev`, `enum fc_ct_fs_type`, `enum fc_ct_cmd`, `enum fc_ct_reason`, and `enum fc_ct_explan`.

## Control Flow
No functions are defined. A CT exchange is built by populating `fc_ct_hdr`, sending it as the leading bytes of a CT request payload, and interpreting the returned `ct_cmd` as accept, reject, or a service-specific command/response. On reject, `ct_reason`, `ct_explan`, and `ct_vendor` explain the failure.

## Dependencies
It includes `linux/types.h` for `__u8`, `__be16`, and related fixed-width types. Service-specific headers such as `fc_ns.h` build on the generic CT transport contract.

## Integration Points
`fc_ns.h` uses CT directory-service type/subtype and command encoding. `scsi_bsg_fc.h` host and rport CT BSG requests carry the first CT preamble words separately for lower-level drivers. FC fabric-management tools use this header to construct name-server and management-service requests.

## Risks
The `fc_ct_hdr` layout is wire protocol ABI; padding or host-endian accesses would corrupt requests. The list of reasons and explanations is explicitly incomplete, so decoders must preserve unknown values rather than rejecting them prematurely. The IN_ID field is a three-byte N_Port ID and needs byte-wise handling.

## Test and Build Signals
Build validation should check `sizeof(struct fc_ct_hdr) == FC_CT_HDR_LEN` and userspace include-ability. Protocol tests should include CT accept and reject replies, unknown reason codes, and directory-service requests that combine this header with name-server payloads.
