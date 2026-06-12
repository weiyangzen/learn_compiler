# Research: sources/linux/include/uapi/rdma/ib_user_verbs.h

## Purpose
Defines the legacy write-command RDMA uverbs ABI and many core verbs payload structures. It covers context/device/port query, PD/XRCD/MR/MW/CQ/QP/SRQ/AH/flow/WQ/RWQ-indirection-table operations, work requests, completions, and device capability flags.

## Important APIs/Data Structures
- `IB_USER_VERBS_ABI_VERSION`, `IB_USER_VERBS_CMD_THRESHOLD`, `enum ib_uverbs_write_cmds`, and extended command enums define command numbers.
- `struct ib_uverbs_cmd_hdr` and `ib_uverbs_ex_cmd_hdr` prefix command buffers.
- Resource payloads include `get_context`, `query_device`, `query_port`, `alloc_pd`, `reg_mr`, `create_cq`, `create_qp`, `modify_qp`, `post_send`, `post_recv`, `create_srq`, `create_flow`, `create_wq`, and `create_rwq_ind_table` structures.
- `struct ib_uverbs_wc`, `ib_uverbs_send_wr`, `ib_uverbs_recv_wr`, flow-spec structures, and capability enums describe fast-path and filtering data.

## Control Flow
- Legacy users write command buffers beginning with `ib_uverbs_cmd_hdr`; the kernel uses command number plus input/output word counts to parse the rest.
- A normal verbs flow allocates context and PD, registers memory, creates CQs and QPs, transitions QPs through modify commands, posts sends/receives, and polls completions.
- Extended commands add richer query/create/modify operations while preserving older command numbers for compatibility.

## Dependencies
- Includes `<linux/types.h>` and uses fixed-size/aligned fields to keep 32-bit and 64-bit layouts compatible.

## Integration Points
- Core contract for `/dev/infiniband/uverbs*` legacy command writes and for provider `driver_data` tails.
- `ib_user_ioctl_verbs.h` reuses these types while the modern ioctl ABI shifts toward attribute arrays.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- The file documents strict layout rules: do not use C pointer fields and keep large structures padded to stable sizes.
- Flexible driver-data tails and variable-length arrays require length validation to avoid user/kernel overrun bugs.
- Capability flag bits include deprecated/reserved gaps that must not be repurposed casually.

## Test/Build Signals
- Build signal is rdma-core and kernel uverbs code compiling against the same command structures.
- Runtime signals are successful verbs smoke tests: context query, MR registration, CQ/QP creation, post-send/recv, CQ polling, and flow creation where supported.

