# Research: sources/linux/include/uapi/rdma/qedr-abi.h

## Purpose
Defines QLogic/Cavium QEDR RoCE provider ABI structures for context, PD, CQ, QP, SRQ, DPM mode, and doorbell records.

## Important APIs/Data Structures
- `QEDR_ABI_VERSION` version-tags the provider ABI.
- `enum qedr_alloc_ucontext_flags`, `qedr_rdma_dpm_type`, and DPM size macros describe context and doorbell push mode capabilities.
- `struct qedr_alloc_ucontext_req/resp`, `qedr_alloc_pd_ureq/uresp`, `qedr_create_cq_ureq/uresp`, `qedr_create_qp_ureq/uresp`, `qedr_create_srq_ureq/uresp`, and `qedr_user_db_rec` are the main ABI payloads.

## Control Flow
- User space negotiates context flags and DPM behavior, allocates PD/CQ/QP/SRQ resources, and uses returned doorbell metadata to drive queues.
- QP create requests include queue addresses and capabilities; responses return IDs and offsets required by the provider.

## Dependencies
- Includes `<linux/types.h>` and extends generic uverbs objects.

## Integration Points
- Used by the qedr rdma-core provider and kernel QEDR driver.
- Doorbell push mode is a provider-specific performance path integrated into generic queue creation.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- DPM capability and size values must match hardware limits; overestimating inline push space can corrupt posts.
- Doorbell record layout is shared with user fast paths and must remain stable.

## Test/Build Signals
- Build signal is provider/kernel compilation with `QEDR_ABI_VERSION` 8.
- Runtime signals are successful resource creation and correct DPM/doorbell operation under send traffic.

