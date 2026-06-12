# Research: sources/linux/include/uapi/rdma/bnxt_re-abi.h

## Purpose
Defines Broadcom NetXtreme-E RoCE userspace provider ABI data and driver-specific ioctl-object namespaces. It extends core uverbs with allocation, queue, doorbell, page, toggle-memory, and packet-pacing capability structures.

## Important APIs/Data Structures
- `BNXT_RE_ABI_VERSION` version-tags the provider ABI.
- `struct bnxt_re_uctx_req`, `bnxt_re_uctx_resp`, `bnxt_re_pd_resp`, `bnxt_re_cq_req/resp`, `bnxt_re_qp_req/resp`, `bnxt_re_srq_req/resp`, `bnxt_re_packet_pacing_caps`, `bnxt_re_query_device_ex_resp`, and `bnxt_re_db_region` are the main payloads.
- Enums define WQE modes, request/response masks, shared-page offsets, provider object IDs, page allocation methods/attrs, notification methods, toggle-memory attrs, and DPI doorbell-region attrs.

## Control Flow
- Context allocation advertises chip/page/doorbell capabilities, then PD/CQ/QP/SRQ creation exchanges user buffer addresses and driver identifiers.
- Driver-specific ioctl methods allocate pages or doorbell regions and expose toggle-memory state for user-space doorbell handling.
- Capability masks determine which optional response fields are valid.

## Dependencies
- Includes `<linux/types.h>` and `<rdma/ib_user_ioctl_cmds.h>` for fixed types and uverbs namespace constants.

## Integration Points
- Consumed by bnxt_re provider support in rdma-core and by the kernel bnxt_re driver through uverbs command data.
- Provider object and method enums plug into the common RDMA ioctl dispatch namespace.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Namespace constants use driver-ID ranges; collisions with core or other provider IDs would route attributes incorrectly.
- Doorbell and page offsets are mmap-facing values, so wrong sizes or masks can corrupt user/kernel queue coordination.

## Test/Build Signals
- Build signal is provider and kernel code compiling against the same ABI version and object IDs.
- Runtime signals are successful context allocation, queue creation, mmap of doorbell/page regions, and packet pacing caps reflected in query-device responses.

