# Research: sources/linux/include/linux/qed/qed_nvmetcp_if.h

## Purpose
`qed_nvmetcp_if.h` is the public NVMe/TCP client interface for QED. It defines device info, task block metadata, connection offload/update parameters, SGL and task initialization parameters, async callbacks, TCP port filters, and the `qed_nvmetcp_ops` operation table.

## Important APIs/Data Structures
- Limits and headers: `QED_NVMETCP_MAX_IO_SIZE`, common command/non-IO header size macros.
- Callback type: `nvmetcp_event_cb_t`.
- Device/task info: `struct qed_dev_nvmetcp_info` and `struct qed_nvmetcp_tid`.
- Connection identity/offload/update: `struct qed_nvmetcp_id_params`, `struct qed_nvmetcp_params_offload`, and `struct qed_nvmetcp_params_update`.
- IO data path: `struct nvmetcp_sge`, `struct storage_sgl_task_params`, and `struct nvmetcp_task_params`.
- Operations: start/stop, acquire/release, offload/update/destroy, clear SQ, TCP port filters, read/write IO init, ICReq exchange init, and task cleanup init.

## Control Flow
The client obtains ops, starts common QED resources, registers callbacks, starts NVMe/TCP with task blocks and async event context, configures TCP port filters, acquires/offloads a connection, updates negotiated IO/digest parameters, initializes per-task read/write or ICReq exchanges with SGL data, handles completions/events through firmware, clears or destroys connections, removes filters, and stops the function.

## Dependencies
It includes `<linux/types.h>`, `qed_if.h`, `storage_common.h`, and `nvmetcp_common.h`. It references Linux NVMe/TCP structures through `nvmetcp_common.h`.

## Integration Points
- Firmware ABI for WQEs, CQEs, and task contexts comes from `nvmetcp_common.h`.
- Common PF resource configuration comes from `qed_if.h`.
- LL2 access is exposed through `qed_nvmetcp_ops.ll2`.
- SGL task parameters connect upper NVMe command/SGL state to firmware task contexts.

## Risks
- SGL physical and virtual pointers must remain valid through firmware task execution.
- Digest/PDU limits in update parameters must match the NVMe/TCP negotiation and common header size macros.
- TCP port filters can affect which traffic is offloaded; stale filters can misroute future connections.
- Async events may race with connection destroy or task cleanup, so callback context lifetime is critical.

## Test/Build Signals
- Compile clients with NVMe/TCP and storage common headers.
- Runtime tests should cover port filter add/remove/clear, connection offload/update/destroy, read IO, write IO, ICReq exchange, task cleanup, digest on/off, maximum IO size boundary, and async events.
