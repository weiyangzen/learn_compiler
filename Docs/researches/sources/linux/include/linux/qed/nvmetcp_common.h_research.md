# Research: sources/linux/include/linux/qed/nvmetcp_common.h

## Purpose
`nvmetcp_common.h` defines the NVMe/TCP firmware ABI for QED. It provides function initialization, connection offload/update/termination formats, WQE and CQE layouts, task context structures, NVMe/TCP-specific error metadata, DIF flags, and doorbell data.

## Important APIs/Data Structures
- Function/control ramrods: `struct nvmetcp_spe_func_init`, `struct nvmetcp_init_ramrod_params`, `enum nvmetcp_ramrod_cmd_id`, `struct nvmetcp_spe_conn_offload`, `struct nvmetcp_conn_update_ramrod_params`, and `struct nvmetcp_spe_conn_termination`.
- Connection/task formats: `struct nvmetcp_conn_offload_params`, `struct nvmetcp_host_cccid_itid_entry`, `struct nvmetcp_task_hdr`, aligned task header, storm task state/aggregation contexts, and `struct e5_nvmetcp_task_context`.
- IO queue formats: `struct nvmetcp_wqe`, `enum nvmetcp_wqe_type`, `enum nvmetcp_task_type`, and `struct nvmetcp_db_data`.
- Completion/event formats: `struct nvmetcp_glbl_queue_entry`, `enum nvmetcp_eqe_opcode`, `struct nvmetcp_fw_cqe`, `union nvmetcp_fw_cqe_data`, `enum nvmetcp_fw_cqes_type`, and ICResp metadata.
- Protocol dependencies: it includes `"tcp_common.h"` and `<linux/nvme-tcp.h>` for TCP/NVMe PDU definitions.

## Control Flow
The described flow is function init, connection offload with TCP and NVMe/TCP mode fields, connection parameter update for digest and PDU sizes, task/WQE initialization for read/write or ICReq exchange, firmware CQE/EQE completion, and connection/task cleanup through termination or cleanup entries.

## Dependencies
It depends on `tcp_common.h` for TCP offload context definitions and `<linux/nvme-tcp.h>` for NVMe/TCP PDU structures. It also uses QED common primitives such as `struct regpair` in task and SGE-related formats through included headers.

## Integration Points
- `qed_nvmetcp_if.h` exposes public operations that wrap the ABI here, including IO task initialization helpers and TCP port filters.
- `qed_if.h` provides NVMe/TCP PF parameters such as queue counts, task counts, CQ entries, debug mode, LL2 OOO queue, and minimum RTO.
- Storage SGL handling in the public interface maps into WQE/task context fields defined here.

## Risks
- NVMe/TCP uses host and controller command identifiers; table and range fields must be sized consistently or completions can map to the wrong task.
- Digest, PDU length, and DIF error bits must match negotiated NVMe/TCP options.
- The header has E5-specific task contexts; using these layouts with the wrong hardware/firmware generation would be unsafe.
- TCP offload state and NVMe/TCP mode flags must be synchronized during connection handoff.

## Test/Build Signals
- Build success for NVMe/TCP QED clients confirms type and include compatibility.
- Runtime tests should include ICReq exchange, read and write IO, digest enabled/disabled, task cleanup, connection termination, and TCP port filter behavior.
- CQE error bit handling should be covered with negative tests for digest, DIF, invalid connection, and PDU opcode errors.
