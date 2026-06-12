# Research: sources/linux/drivers/infiniband/hw/efa/efa_admin_cmds_defs.h

## Purpose
`efa_admin_cmds_defs.h` defines the EFA admin command ABI used between the Linux driver and EFA device firmware. It enumerates admin opcodes, feature IDs, QP states/types, stats classes, command/response payloads, feature descriptors, EQ/AENQ/host-info structures, and bit masks for packed command fields.

## Important APIs/Data Structures
- API version constants are `EFA_ADMIN_API_VERSION_MAJOR` and `EFA_ADMIN_API_VERSION_MINOR`.
- `enum efa_admin_aq_opcode` covers QP, AH, MR, CQ, feature, stats, PD, UAR, EQ, and alloc-MR commands.
- QP structs include create/modify/query/destroy commands and responses plus `efa_admin_qp_alloc_size`.
- AH, MR, CQ, stats, feature, PD, UAR, EQ, AENQ, MMIO read response, and host-info structs define the firmware payloads.
- Feature descriptors include device attributes, queue attributes, event queue attributes, AENQ config, network attributes, and hardware hints.
- `EFA_ADMIN_*_MASK` macros define packed field masks for flags, capabilities, permissions, and host info fields.

## Control Flow
The header has no runtime control flow. Driver code fills a command struct, sets its common opcode, submits it through the admin queue, and interprets the paired response struct. The device feature flow uses GET_FEATURE/SET_FEATURE payload unions. Resource lifecycle flows follow create/modify/query/destroy command families for QP, AH, CQ, EQ, PD, UAR, and MR.

## Dependencies
It depends on common memory-address definitions from included EFA common headers through users of `efa_common_mem_addr`, bit macros such as `BIT()` and `GENMASK()`, and the common admin queue descriptor definitions in `efa_admin_defs.h`. It is included by `efa_com.h` and command-building code.

## Integration Points
`efa_com.c` submits these command structures through `efa_com_cmd_exec()`. Verbs and main driver code use the command definitions to create/destroy RDMA resources, query features/stats, set AENQ configuration, and report host metadata. The Kbuild Makefile links command users into `efa.o`.

## Risks
This file is firmware ABI: field ordering, widths, and masks must match device expectations. Many fields are marked MBZ, so command builders must zero structs before use. Some fields are deprecated or conditional, such as `inline_buf_size` versus `inline_buf_size_ex`; callers must prefer the correct descriptor when supported. Large MR and indirect PBL modes require exact interpretation of control-buffer descriptors and page counts.

## Test/Build Signals
Compilation validates type availability and mask names. Runtime signals are successful admin command execution for QP/CQ/MR/PD/UAR/EQ lifecycle, feature query, stats query, and host-info reporting. ABI compatibility is indirectly tested by `efa_com_validate_version()` and by device acceptance of zeroed command structs with expected packed masks.
