# Research: sources/linux/include/linux/nvme-fc-driver.h

## Purpose
`nvme-fc-driver.h` defines the low-level driver interface between Fibre Channel LLDDs and the NVMe-FC host and target transports. It specifies common link-service request/response objects, host port registration, remote port management, FCP I/O requests, target port registration, target FCP operations, and invalidation/abort callbacks.

## Important APIs/Data Structures
- `struct nvmefc_ls_req` and `struct nvmefc_ls_rsp` describe LS request buffers, response buffers, DMA addresses, private LLDD storage, and completion callbacks.
- Host-side structures include `nvme_fc_port_info`, `nvmefc_fcp_req`, `nvme_fc_local_port`, `nvme_fc_remote_port`, and `nvme_fc_port_template`.
- Target-side structures include `nvmet_fc_port_info`, `nvmefc_tgt_fcp_req`, `nvmet_fc_target_port`, and `nvmet_fc_target_template`.
- Host APIs register/unregister local and remote ports, rescan ports, set devloss timeout, receive LS requests, and retrieve request UUIDs.
- Target APIs register/unregister target ports, receive LS and FCP requests, invalidate hosts, and report FCP aborts.

## Control Flow
An LLDD registers local host ports or target ports with a port info structure and an operation template. The NVMe-FC transport calls LLDD callbacks to create/delete queues, issue LS requests, perform FCP I/O, abort operations, transmit LS responses, and map queues. Conversely, the LLDD calls receive-entry APIs when FC link events deliver LS or FCP command IUs, then completes transport-supplied work by invoking the embedded done callbacks.

## Dependencies
The header depends on scatterlists, block multiqueue maps, DMA addresses, Fibre Channel exchange concepts, and NVMe-FC IU definitions from `nvme-fc.h`. It also uses Linux device pointers for registration.

## Integration Points
FC adapter drivers implement these templates to support NVMe host or NVMe target roles. The host interface integrates with NVMe controller discovery and I/O queues; the target interface integrates with `nvmet` command execution and response generation.

## Risks
Ownership and completion ordering are critical: LLDD-provided exchange structures must remain valid until the documented done or release callbacks run. Target `fcp_op` may synchronously call back into the LLDD again after a done callback, so drivers must snapshot fields they need after completion. Mandatory callbacks and queue/SG limits must match hardware capabilities.

## Test/Build Signals
Validation should cover local/remote/target port register and asynchronous unregister, LS request success and abort, FCP read/write/no-data I/O, queue creation/deletion, devloss handling, host invalidation, and target abort cleanup. DMA mapping and scatterlist boundary behavior should be tested with maximum SG segment counts.
