# Research: sources/linux/include/uapi/rdma/hns-abi.h

## Purpose
Defines Huawei HNS RoCE provider ABI payloads for CQ, SRQ, QP, AH, PD, and ucontext operations.

## Important APIs/Data Structures
- `struct hns_roce_ib_create_cq/resp`, `hns_roce_ib_create_srq/resp`, `hns_roce_ib_create_qp/resp`, `hns_roce_ib_modify_qp_resp`, `hns_roce_ib_alloc_ucontext/resp`, `hns_roce_ib_alloc_pd_resp`, and `hns_roce_ib_create_ah_resp` carry provider data.
- Enums expose CQ/SRQ/QP capability flags, congestion type flags, QP comp-mask bits, and context command flags.

## Control Flow
- User space allocates context/PD, creates CQs and SRQs with user buffers, and creates QPs with capability masks and optional congestion fields.
- Modify-QP responses can report provider-specific state back to user space.

## Dependencies
- Includes `<linux/types.h>` and is carried through core RDMA uverbs operations.

## Integration Points
- Used by the hns RoCE rdma-core provider and kernel driver.
- HNS-specific capability flags extend generic RDMA queue object creation without changing core structs.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Comp masks must be honored so older user space and kernels ignore unsupported optional fields cleanly.
- Congestion and queue capability flags are hardware-facing and can cause silent performance or correctness issues if misread.

## Test/Build Signals
- Build signal is successful provider and kernel compilation against the same structures.
- Runtime signals are successful context/queue creation and expected capability bits in returned responses.

