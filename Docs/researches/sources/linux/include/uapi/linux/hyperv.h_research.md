# Research: sources/linux/include/uapi/linux/hyperv.h

## Purpose
This header defines user-visible message formats for Hyper-V guest services. It covers Volume Shadow Copy Service messages, file copy messages, key-value-pair exchange records, IP address payloads, operation codes, versions, status values, and limits.

## Important APIs and Data Structures
VSS definitions include `hv_vss_op`, `hv_vss_hdr`, feature-check structs, and `hv_vss_msg`. File copy uses `hv_fcopy_op`, `hv_fcopy_hdr`, `hv_start_fcopy`, and `hv_do_fcopy`. KVP uses pool/op enums, `hv_kvp_hdr`, exchange value/get/set/delete/enumerate/register structs, `hv_kvp_msg`, and `hv_kvp_ip_msg`.

## Control Flow
The host sends a service operation to the guest daemon through the kernel channel. User space decodes the operation-specific header, performs VSS, file copy, KVP, or IP configuration work, and returns a status or response payload.

## Dependencies
It includes `<linux/types.h>` for fixed-width UAPI fields.

## Integration Points
The definitions integrate with Hyper-V guest utilities and kernel drivers that bridge host service channels to user-space daemons.

## Risks
Wide-character buffers, fixed path/key/value sizes, and versioned operations require strict bounds checking. Host status constants must be preserved exactly, and old registration opcodes remain part of compatibility.

## Test and Build Signals
Build signals include Hyper-V daemon compilation. Runtime signals include successful VSS freeze/thaw negotiation, file copy start/data/write completion, KVP enumerate/get/set/delete operations, and IP configuration messages with expected status codes.
