# Research: sources/linux/include/uapi/rdma/siw-abi.h

## Purpose
Defines software iWARP (SIW) provider ABI structures for context, CQ, QP, SRQ, MR, work queue entries, scatter-gather entries, completion records, and CQ control.

## Important APIs/Data Structures
- `SIW_ABI_VERSION`, `SIW_MAX_SGE`, object-key constants, and node description constants define provider limits.
- `struct siw_uresp_create_cq`, `siw_uresp_create_qp`, `siw_ureq_reg_mr`, `siw_uresp_reg_mr`, `siw_uresp_create_srq`, and `siw_uresp_alloc_ctx` cover resource exchange.
- `enum siw_opcode`, `siw_wqe_flags`, `siw_notify_flags`, `siw_wc_status`, plus `struct siw_sqe`, `siw_rqe`, `siw_cqe`, and `siw_cq_ctrl` define fast-path queue layout.

## Control Flow
- User space maps software queues, fills SQEs/RQEs with opcodes and SGEs, and reads CQEs/status through shared memory.
- MR registration passes STag/key information and responses return keys used by work requests.
- CQ control flags coordinate notification and polling behavior.

## Dependencies
- Includes `<linux/types.h>`.

## Integration Points
- Used by the SIW rdma-core provider and kernel software iWARP driver.
- Maps generic RDMA verbs semantics onto TCP/iWARP software queues.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Shared queue entries are fast-path ABI; changing opcode or flag values breaks user-space posting.
- The `SIW_MAX_INLINE` calculation depends on `struct siw_sge` size and maximum SGE count.

## Test/Build Signals
- Build signal is SIW provider/kernel code compiling with ABI version 1.
- Runtime signals are successful software iWARP connection, MR registration, queue posting, and CQ completion status handling.

