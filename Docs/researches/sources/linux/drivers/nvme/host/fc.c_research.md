# Research: sources/linux/drivers/nvme/host/fc.c

## Purpose

`fc.c` implements the NVMe over Fibre Channel host transport. It lets low-level FC drivers register local and remote NVMe-capable FC ports, binds those ports to the NVMe fabrics controller model, creates FC-NVME associations and per-queue connections, submits NVMe commands as FC FCP I/O exchanges, handles link-service requests, and performs reconnect/delete recovery when link state or command completion fails.

## Important APIs/Data Structures

- Public LLDD-facing entry points: `nvme_fc_register_localport`, `nvme_fc_unregister_localport`, `nvme_fc_register_remoteport`, `nvme_fc_unregister_remoteport`, `nvme_fc_rescan_remoteport`, `nvme_fc_set_remoteport_devloss`, `nvme_fc_rcv_ls_req`, and `nvme_fc_io_getuuid`.
- `struct nvme_fc_lport` wraps `struct nvme_fc_local_port`, LLDD `nvme_fc_port_template` callbacks, an endpoint IDA, active remote-port accounting, and the physical DMA device.
- `struct nvme_fc_rport` wraps `struct nvme_fc_remote_port`, controller and LS request lists, received-LS work, dev-loss timeout state, and active-controller accounting.
- `struct nvme_fc_ctrl` embeds the shared `struct nvme_ctrl` and owns FC queues, association id, admin/I/O blk-mq tag sets, reconnect/error work, AEN operations, and association lifecycle flags.
- `struct nvme_fc_queue` records the FC queue number, LLDD queue handle, connection id, command sequence number, live/connected bits, and queue sizing.
- `struct nvme_fc_fcp_op` is the request-private object whose first member is `struct nvme_request`; it carries the FC command IU, response IU, `nvmefc_fcp_req`, state machine, scatter-gather count, and request pointers.
- LS request/receive helpers use `struct nvmefc_ls_req_op` and `struct nvmefc_ls_rcv_op` to combine FC-NVME LS wire buffers, DMA addresses, completions, callback state, and list membership.
- Transport integration objects are `nvme_fc_ctrl_ops`, `nvme_fc_mq_ops`, `nvme_fc_admin_mq_ops`, and `nvme_fc_transport`.

## Control Flow

- Module init registers a temporary `fc` class, creates `fc_udev_device` for FC discovery uevents, then registers the `fc` fabrics transport. Exit deletes controllers for all registered rports, unregisters the transport, and tears down the class/device.
- Local-port registration validates required LLDD callbacks, reuses a previously deleted matching local port when possible, otherwise allocates a new lport, assigns a port number, stores LLDD private storage, and links it into `nvme_fc_lport_list`.
- Remote-port registration first tries to resume a deleted matching rport within its dev-loss window. On a fresh rport it allocates endpoint state, sets `dev_loss_tmo`, links it under the lport, initializes received-LS work, and emits discovery uevents for discovery-capable targets.
- Controller creation parses `traddr` and `host_traddr`, finds matching online lport/rport pairs, allocates an `nvme_fc_ctrl`, initializes the embedded `nvme_ctrl`, allocates the admin tag set, enters `NVME_CTRL_CONNECTING`, and runs the initial connect work synchronously.
- Association creation creates the admin FC queue, sends Create Association LS, runs the fabrics admin connect command, enables and finishes the controller, verifies FC-specific constraints such as no in-capsule data offset and mandatory SGL support, initializes AEN operations, creates/connects I/O queues, marks the controller live, and starts NVMe core work.
- Command submission enters through blk-mq `queue_rq`. It checks rport/queue readiness, asks core code to build the NVMe command, derives data direction from physical segments, maps SG data, formats the FC-NVME CMD IU and transport SGL descriptor, starts the block request, and calls the LLDD `fcp_io` callback.
- Completion runs through `nvme_fc_fcpio_done`. It transitions the op state, validates LLDD status, transfer length, and optional ERSP IU content, fabricates or extracts the NVMe completion status/result, completes AENs through `nvme_complete_async_event`, or completes normal requests through `nvme_try_complete_req`/`nvme_fc_complete_rq`. Transport-level errors schedule reset recovery.
- Error recovery resets only from live state, or aborts outstanding I/O immediately if the controller is still connecting. Reset work stops the NVMe controller, deletes the FC association, changes state to connecting, then either reconnects immediately or schedules reconnect/delete based on rport state, reconnect limits, and dev-loss timeout.
- Association deletion marks transport I/O termination, aborts outstanding blk-mq requests and AEN operations through LLDD abort callbacks, waits for abort completions, optionally sends Disconnect Association LS, answers any deferred received disconnect LS, deletes hardware queues, frees queue state, and unquiesces queues so later I/O fails quickly.
- Received LS requests are copied into owned buffers, DMA-mapped for responses, queued on the rport, and processed by workqueue. Disconnect Association can be matched to an active association, trigger error recovery, and defer the ACC response until exchanges have been aborted; unsupported or invalid LS commands receive RJT responses.

## Dependencies

- Shared NVMe host core contracts from `nvme.h`: controller state machine, request-private layout, blk-mq allocation helpers, queue quiesce/unquiesce, reset/delete APIs, async events, and command setup/completion.
- NVMe fabrics helpers from `fabrics.h`: connect commands, option parsing/matching, register access shims, reconnect policy, and address formatting hooks.
- FC-NVME protocol structures and constants from `<linux/nvme-fc.h>`, `<linux/nvme-fc-driver.h>`, and local `fc.h`.
- Kernel facilities: blk-mq, DMA mapping, scatterlists, IDA, krefs, spinlocks, workqueues, delayed work, wait queues, module/class/device registration, uevents, parser helpers, and optional blk-cgroup FC appid support.
- LLDD callbacks supplied in `struct nvme_fc_port_template`: `ls_req`, `ls_abort`, `fcp_io`, `fcp_abort`, optional `create_queue`, `delete_queue`, `map_queues`, `xmt_ls_rsp`, and delete callbacks.

## Integration Points

- The fabrics layer calls `nvme_fc_create_ctrl` through `nvmf_transport_ops` when userspace asks to connect with transport `fc` and valid local/remote FC transport addresses.
- Low-level FC drivers integrate by registering local/remote ports and by fulfilling the callback contract for LS exchange, FCP I/O, aborts, queue creation, and response transmit.
- NVMe core integrates through `struct nvme_ctrl_ops`, admin/I/O blk-mq ops, controller reset/delete work, async event submission, and normal request completion.
- Userspace discovery integrates indirectly through uevents carrying `NVMEFC_HOST_TRADDR` and `NVMEFC_TRADDR`, plus the class attribute `nvme_discovery`.
- Optional cgroup appid integration exposes `appid_store` and lets LLDDs query a request-associated appid via `nvme_fc_io_getuuid`.

## Risks

- Lifetime is highly concurrent: lports, rports, controllers, LS ops, and FCP ops use krefs, lists, workqueues, and callbacks from LLDD context. Missing a get/put or list removal can leak, double free, or race unload.
- Association teardown depends on abort callbacks eventually completing through the normal done path. LLDDs that fail to complete aborted exchanges can hang deletion in `ioabort_wait`.
- Disconnect Association handling intentionally defers ACC transmission until after exchange aborts; changing that ordering can violate FC-NVME teardown expectations.
- `dev_loss_tmo` and reconnect-delay math affect whether controllers reconnect or are deleted. Off-by-one or jiffies mistakes can produce premature data path failure or indefinite retries.
- The fcloop/null-device DMA wrappers intentionally no-op DMA operations when `dev` is NULL; changes to mapping assumptions can break loopback testing or real DMA devices differently.
- Completion validation treats malformed ERSP, bad transfer length, or LLDD status as association-failing transport errors. Relaxing this risks command ordering/synchronization bugs with the target.

## Test/Build Signals

- Build signals: module compiles as `nvme-fc`, exports the LLDD-facing symbols, and registers `module_init`/`module_exit` plus `MODULE_ALIAS("nvme-fc")`.
- Transport registration signal: `nvmf_register_transport(&nvme_fc_transport)` succeeds and `fc` appears as an NVMe fabrics transport.
- Port lifecycle signal: LLDD registration calls succeed, repeated local/remote registrations either resume deleted objects or reject duplicates with the expected errors, and unregister triggers dev-loss/reconnect or delete behavior.
- Connect signal: logs show Create Association, admin connect, I/O queue connect, and `controller connect complete`; failure paths log create-association validation or reconnect attempts.
- I/O signal: blk-mq requests complete through `nvme_fc_fcpio_done`, timeout paths abort commands, and malformed completions schedule reset work.
- Discovery/sysfs signal: writing `nvme_discovery` emits discovery uevents; optional `appid_store` accepts `cgroupid:appid` input only when `CONFIG_BLK_CGROUP_FC_APPID` is enabled.
