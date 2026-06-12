# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_nvmetcp_fw_funcs.h

## Purpose
`qed_nvmetcp_fw_funcs.h` declares the NVMe/TCP task-context initialization helpers used by the QED NVMeTCP operations table.

## Important APIs/Data Structures
- `init_nvmetcp_host_read_task()` initializes read I/O task context and SQE state.
- `init_nvmetcp_host_write_task()` initializes write I/O task context and SQE state.
- `init_nvmetcp_init_conn_req_task()` initializes initial connection request/login task state with TX and RX SGLs.
- `init_cleanup_task_nvmetcp()` initializes a cleanup SQE.
- The declared functions operate on `struct nvmetcp_task_params`, NVMe TCP PDU headers, NVMe commands, and `struct storage_sgl_task_params`.

## Control Flow
The header itself contains no executable control flow. Under `CONFIG_QED_NVMETCP`, it exposes prototypes; under the disabled branch it provides no stub implementations.

## Dependencies
It includes Linux kernel/module/PCI/list/mm/type headers plus QED common, storage, NVMeTCP firmware, and public NVMeTCP interface headers. These supply all task, PDU, command, SGL, and firmware-context types used by the prototypes.

## Integration Points
`qed_nvmetcp.c` includes this header and assigns these helpers to `init_read_io`, `init_write_io`, `init_icreq_exchange`, and `init_task_cleanup` in `struct qed_nvmetcp_ops`. Upper-layer offload code uses those callbacks through the exported NVMeTCP ops interface.

## Risks
Because the disabled `CONFIG_QED_NVMETCP` branch has no stubs, any caller using these functions must also be build-gated. Prototype changes must remain synchronized with the public `qed_nvmetcp_ops` callback types.

## Test/Build Signals
Compile with `CONFIG_QED_NVMETCP` enabled to verify prototypes match `qed_nvmetcp_fw_funcs.c` definitions and ops-table assignments. Disabled builds should confirm no ungated caller references these symbols.
