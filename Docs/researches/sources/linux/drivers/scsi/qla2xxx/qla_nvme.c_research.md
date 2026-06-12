# Research: sources/linux/drivers/scsi/qla2xxx/qla_nvme.c

## Purpose
`qla_nvme.c` implements the qla2xxx low-level driver binding to the Linux NVMe-FC transport. It registers local and remote NVMe-FC ports, maps NVMe queues to qla qpairs, posts FC-NVMe FCP commands, sends and aborts NVMe link-service requests, handles unsolicited FC-NVMe LS receive packets, builds reject/terminate LS4 pass-through IOCBs, and completes NVMe requests back to the transport.

## Important APIs/Data Structures
- Registration APIs: `qla_nvme_register_hba()`, `qla_nvme_register_remote()`, `qla_nvme_unregister_remote_port()`, and `qla_nvme_delete()`.
- Transport callback table: `qla_nvme_fc_transport` provides `create_queue`, `ls_req`, `ls_abort`, `fcp_io`, `fcp_abort`, `xmt_ls_rsp`, `map_queues`, and delete callbacks to NVMe-FC.
- Per-request private state: `struct nvme_private` tracks the active SRB, NVMe-FC descriptor, completion work, abort work, status, and command lock for transport-originated requests.
- Unsolicited LS state: `struct qla_nvme_unsol_ctx` tracks the VHA, fcport, SRB, response descriptor, work items, exchange address, N_Port handle, OX_ID, status, and list linkage.
- IOCB builders and abort helpers: `qla2x00_start_nvme_mq()`, `qla_nvme_abort_work()`, `qla_nvme_abort_set_option()`, `qla_nvme_abort_process_comp_status()`, `qla_nvme_ls_reject_iocb()`, and `qla2xxx_process_purls_iocb()`.

## Control Flow
Local-port registration clamps `ql2xnvme_queues` to supported qpair capacity, fills `nvme_fc_port_info` from the VHA WWNs and port ID, and calls `nvme_fc_register_localport()` under `vport_lock`. Remote-port registration checks NVMe enablement and PRLI target/discovery roles, registers the transport remote port, sets devloss timeout, stores the backing `fc_port`, and marks the fcport registered.

For FCP I/O, NVMe-FC calls `qla_nvme_post_cmd()`. The driver validates qpair and fcport state, rejects resetting/deleted ports, selects a qpair, allocates a qpair SRB, initializes `nvme_private` locking and krefs, and calls `qla2x00_start_nvme_mq()`. That function reserves a handle and firmware resources, checks ring space, marks admin async events, fills a `cmd_nvme` IOCB with command IU, response IU, payload DSDs, control flags, EDIF and first-burst bits, advances the ring, rings firmware, and optionally processes pending responses.

For link services, `qla_nvme_ls_req()` and `qla_nvme_xmt_ls_rsp()` allocate SRBs, attach transport descriptors, synchronize DMA, and start SRBs. Completion callbacks schedule work that drops krefs and invokes transport `done()` callbacks outside the immediate interrupt path. Abort callbacks acquire the per-request lock, take a kref if the SRB is still live, then schedule common abort work that calls the adapter `abort_command()` path.

For unsolicited LS receive packets, `qla2xxx_process_purls_iocb()` maps VP index to VHA, finds the source fcport by N_Port ID, copies the full PureX packet, allocates `qla_nvme_unsol_ctx`, links it on `fcport->unsol_ctx_head`, and queues it for `qla2xxx_process_purls_pkt()`. The queued worker passes the request to `nvme_fc_rcv_ls_req()`. If validation or transport handling fails, the driver sends an FC-NVMe LS reject or exchange terminate IOCB and consumes/free resources.

## Dependencies
- Includes `qla_nvme.h`, Linux scatterlist, delay, NVMe, NVMe-FC, and blk-mq headers.
- Depends on the NVMe-FC transport API: local/remote port registration, queue callbacks, LS/FCP request descriptors, `nvme_fc_rcv_ls_req()`, and devloss management.
- Depends on qla2xxx shared queue/SRB helpers, qpair allocation/mapping, IOCB allocation, PureX copy/queue helpers, abort handling, DPC flags, EDIF state, firmware resource accounting, and FC port discovery state.
- Uses packet formats from `qla_nvme.h` and common continuation IOCBs from the qla2xxx request ring infrastructure.

## Integration Points
- Bridges FC discovery PRLI results in `fc_port` to NVMe-FC transport port roles and remote-port lifecycle.
- Bridges blk-mq queue maps to PCI interrupt affinity through `blk_mq_map_hw_queues()`.
- Bridges qla request rings to NVMe-FC I/O by converting `nvmefc_fcp_req` and `nvmefc_ls_req` descriptors into firmware IOCBs.
- Integrates abort completion policy with common qla ABTS handling through `ql2xabts_wait_nvme`, `QLA_ABTS_WAIT_ENABLED()`, and abort IOCB option/status helpers.
- Unsolicited LS handling integrates qla PureX packet assembly with NVMe-FC LS receive and response callbacks.

## Risks
- Lifetime management is subtle: `sp->priv`, transport private descriptors, krefs, workqueue callbacks, and abort paths must agree or completion can race with abort/delete.
- Queue bounds and resource accounting in `qla2x00_start_nvme_mq()` must stay aligned with firmware handle tables, qpair ring sizes, and continuation DSD counts.
- The queue clamp in `qla_nvme_register_hba()` depends on `ha->max_qpairs`; off-by-one behavior affects admin and I/O queue mapping.
- Unsolicited LS paths assume the remote NVMe port and `rport->private` are valid after fcport lookup; logout/delete races need careful handling.
- DMA synchronization and direction flags must match transport buffers or firmware can see stale LS/FCP payloads.
- First-burst, EDIF, and admin async-event flags alter firmware behavior and need protocol-specific validation.

## Test/Build Signals
- Compile coverage requires `CONFIG_NVME_FC` enabled to type-check all transport callbacks and request structures; disabled builds should still return cleanly through `IS_ENABLED(CONFIG_NVME_FC)` guards.
- Runtime signals include local/remote registration logs, qpair allocation logs, failed `qla2x00_start_sp()`/`qla2x00_start_nvme_mq()` messages, LS reject logs, and abort completion debug output.
- Functional validation should cover local/remote port register/unregister, admin queue and I/O queue creation, read/write/no-data FCP commands, async event commands, LS request/response, unsolicited LS accept and reject paths, abort with and without ABTS wait, link loss/resetting fcports, and teardown races.
