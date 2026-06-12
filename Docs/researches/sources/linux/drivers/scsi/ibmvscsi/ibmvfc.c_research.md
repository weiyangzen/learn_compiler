# Research: sources/linux/drivers/scsi/ibmvscsi/ibmvfc.c

## Purpose

`ibmvfc.c` implements the IBM POWER Virtual Fibre Channel client driver. It binds to VIO devices identified as `fcp` / `IBM,vfc-client`, registers a SCSI host and FC transport, negotiates NPIV login with the VIOS partner, discovers FC targets, maps SCSI commands into IBMVFC FCP command IUs, and moves those IUs over the hypervisor command/response queues.

The file is responsible for the active behavior behind the protocol definitions in `ibmvfc.h`: module parameters, queue allocation, CRQ and sub-CRQ registration, command submission, interrupt completion, target login/logout sequencing, error recovery, BSG passthrough, sysfs attributes, suspend resume handling, and module registration.

## Important APIs and Data Structures

The driver exposes a Linux SCSI host through `driver_template`. Key SCSI callbacks include `ibmvfc_queuecommand`, `ibmvfc_eh_abort_handler`, `ibmvfc_eh_device_reset_handler`, `ibmvfc_eh_target_reset_handler`, `ibmvfc_eh_host_reset_handler`, `ibmvfc_sdev_init`, `ibmvfc_sdev_configure`, `ibmvfc_target_alloc`, `ibmvfc_scan_finished`, and `ibmvfc_change_queue_depth`.

The FC transport is exposed through `ibmvfc_transport_functions`. It reports host and target identity, supports LIP through `ibmvfc_issue_fc_host_lip`, terminates remote-port I/O through `ibmvfc_terminate_rport_io`, and implements FC BSG passthrough via `ibmvfc_bsg_request` and `ibmvfc_bsg_timeout`.

The VIO binding is `ibmvfc_driver`, with `ibmvfc_probe`, `ibmvfc_remove`, `ibmvfc_get_desired_dma`, and PM resume support. Module initialization checks `FW_FEATURE_VIO`, attaches the FC transport with `fc_attach_transport`, then registers the VIO driver.

Core runtime objects come from `ibmvfc.h`: `struct ibmvfc_host` tracks host state/action, queues, target list, login buffers, flags, work thread, tasklet, and wait queues; `struct ibmvfc_queue` wraps CRQ, async CRQ, or sub-CRQ rings plus an event pool; `struct ibmvfc_event` is the in-flight work unit; `struct ibmvfc_target` tracks a discovered remote port and its login/logout state.

The major protocol APIs are MAD send helpers for NPIV login/logout, Discover Targets, PLOGI, PRLI, Query Target, Move Login, Implicit Logout, Channel Enquiry, Channel Setup, passthrough, and TMF. The file uses `cmd_status` and lookup helpers such as `ibmvfc_get_cmd_error`, `ibmvfc_get_err_result`, and `ibmvfc_retry_cmd` to translate adapter status/error pairs into SCSI results and retry decisions.

## Control Flow

Initialization starts in `ibmvfc_module_init`, which validates the platform and module parameters, attaches the FC transport, and registers the VIO driver. `ibmvfc_probe` allocates a `Scsi_Host`, initializes `struct ibmvfc_host`, allocates DMA-backed queues and protocol buffers, starts the worker kthread, registers the main CRQ, adds the SCSI host, optionally creates the binary trace file, registers sub-CRQs, sends CRQ init, and triggers `scsi_scan_host`.

CRQ initialization is a two-sided handshake. `ibmvfc_send_crq_init` sends the initial message. `ibmvfc_handle_crq` receives `IBMVFC_CRQ_INIT` or `IBMVFC_CRQ_INIT_COMPLETE`; it replies with init complete when needed and calls `ibmvfc_init_host`. Host initialization sets state to `IBMVFC_INITIALIZING`, blocks SCSI requests, clears async state, schedules target cleanup or relogin, and sets the next job step to `ibmvfc_npiv_login`.

The worker thread `ibmvfc_work` sleeps on `work_wait_q` until `ibmvfc_work_to_do` sees a host or target action. `ibmvfc_do_work` is the main state machine. It handles reset or reenable by purging requests and re-registering CRQs, performs NPIV logout/login actions, runs Discover Targets, allocates target objects from the discovery buffer, advances target login steps, deletes stale rports, unblocks SCSI requests when initialization completes, and schedules asynchronous rport add work.

Target discovery and login are staged. `ibmvfc_discover_targets` fills the DMA discovery buffer. `ibmvfc_alloc_targets` creates or updates `struct ibmvfc_target` entries keyed by SCSI ID and WWPN. New targets usually start with implicit logout, then PLOGI, PRLI, and finally remote-port registration. Existing targets can use Query Target plus ADISC, and moved WWPNs can use Move Login when old I/O prevents normal logout.

SCSI I/O enters through `ibmvfc_queuecommand`. It checks the FC rport and host state, chooses a sub-CRQ if multiqueue channels are active or the main CRQ otherwise, allocates an event, initializes an `ibmvfc_cmd`, maps scatter-gather data with `scsi_dma_map`, copies the CDB into the FCP IU, and submits through `ibmvfc_send_event`. `ibmvfc_send_event` copies the IU to coherent DMA storage, writes the event pointer into the command or MAD tag, starts a timeout if requested, links the event onto the sent list, then sends either `H_SEND_CRQ` or `H_SEND_SUB_CRQ`.

Completions are interrupt driven. The main CRQ IRQ disables VIO interrupts and schedules `ibmvfc_tasklet`, which drains async CRQs first and then response CRQs, placing completed events on a local done queue. Sub-CRQ IRQs call `ibmvfc_drain_sub_crq`, which drains one hardware queue. Both paths validate returned correlation tokens against event pools, reject duplicate completions through `evt->active`, delete timers, trace the end event, and invoke the event callback outside the queue drain loop.

Error recovery uses two families of operations. SCSI EH handlers send VIOS cancel/TMF MADs or FCP TMF commands through `ibmvfc_cancel_all`, `ibmvfc_abort_task_set`, and `ibmvfc_reset_device`, then wait for matched events with `ibmvfc_wait_for_ops`. Host-level failure paths call `ibmvfc_reset_host`, `ibmvfc_hard_reset_host`, or `ibmvfc_link_down`, which block requests, delete targets, purge sent queues, and move the host state machine toward reset or offline.

## Dependencies

The implementation depends heavily on Linux SCSI core APIs, FC transport APIs, blk-mq tags, BSG FC interfaces, DMA mapping, tasklets, IRQ registration, kthreads, wait queues, timers, mempools, krefs, sysfs attributes, and Open Firmware properties.

Platform dependencies are PowerPC pSeries VIO and hypervisor calls: `H_REG_CRQ`, `H_FREE_CRQ`, `H_ENABLE_CRQ`, `H_SEND_CRQ`, `H_REG_SUB_CRQ`, `H_FREE_SUB_CRQ`, `H_SEND_SUB_CRQ`, and `H_VIOCTL`. The module refuses to load without `FW_FEATURE_VIO`.

The file includes only its local protocol header, `ibmvfc.h`, for IBMVFC constants, packed protocol layouts, and runtime object definitions. Build integration comes from `sources/linux/drivers/scsi/ibmvscsi/Makefile`, where `obj-$(CONFIG_SCSI_IBMVFC) += ibmvfc.o`, and from `sources/linux/drivers/scsi/Kconfig`, where `SCSI_IBMVFC` depends on `PPC_PSERIES`, `SCSI`, and `SCSI_FC_ATTRS`.

## Integration Points

The SCSI core sees this as a host template with command queueing, device setup, queue-depth adjustment, scan completion control, and error handlers. `scsi_add_host`, `scsi_scan_host`, `scsi_block_requests`, `scsi_unblock_requests`, `scsi_done`, and `scsi_remove_host` are central integration calls.

The FC transport sees host identity from NPIV login response fields and remote ports from `fc_remote_port_add`, `fc_remote_port_delete`, and `fc_remote_port_rolechg`. Async adapter events are reported upward with `fc_host_post_event`, and rport loss behavior is controlled through `fc_host_dev_loss_tmo` and `ibmvfc_set_rport_dev_loss_tmo`.

User-visible integration includes module parameters for queue depth, target limits, multiqueue channels, migration constraints, timeouts, logging, debug, and Class 3 error recovery. Sysfs host attributes expose partition/device/location names, NPIV version, capabilities, logging level, and requested SCSI channel count. When `CONFIG_SCSI_IBMVFC_TRACE` is enabled, a binary `trace` sysfs file exports the circular command trace.

Hardware and firmware integration occurs through VIO device matching, CRQ/sub-CRQ page registration, VIO interrupts, and DMA-coherent protocol buffers for login, channel setup, discovery, async queues, and event IUs.

## Risks

The state machines are concurrency sensitive. Host action, target action, sent/free event lists, and queue state are protected by combinations of `host_lock`, queue locks, and per-queue list locks. Incorrect lock ordering or callback context changes could deadlock or complete an event twice.

The driver uses event pointers as correlation tokens returned by firmware. Completion paths validate pool membership, but stale or corrupted tokens still produce hard error logging and dropped completions; any future change to event allocation or DMA layout must preserve this contract.

Reset, migration, and channel setup paths interact. `using_channels`, `do_enquiry`, active sub-CRQ counts, and channel cookies are reset across CRQ reset and reenable. Mistakes here can send I/O to an unregistered or unaccepted sub-CRQ.

Error handling has many timeout and fallback paths. `ibmvfc_abort_task_set`, `ibmvfc_cancel_all`, and `ibmvfc_wait_for_ops` intentionally treat some host-reset situations as success so upper layers can wait for commands to return. Changing status handling can either leak commands or over-reset active hosts.

DMA resource sizing depends on module parameters and VIOS-reported limits. `max_sectors`, `scsi_qdepth`, `max_requests`, `max_targets`, and channel count affect coherent allocations, event pool sizing, and negotiated `max_cmds`; invalid combinations can reduce queueing capacity or trigger initialization failure.

Several user inputs are parsed with `simple_strtoul` in sysfs stores and module parameters influence runtime allocation. The code bounds some values, such as `max_sectors` and channel count, but reviewers should check any new parameter path for range and overflow behavior.

## Test and Build Signals

Build selection is controlled by `CONFIG_SCSI_IBMVFC`; the object is built from `drivers/scsi/ibmvscsi/Makefile` as `ibmvfc.o`. `CONFIG_SCSI_IBMVFC_TRACE` gates the binary trace sysfs file and trace helper macros.

A compile smoke test should enable `PPC_PSERIES`, `SCSI`, `SCSI_FC_ATTRS`, `SCSI_IBMVFC`, and preferably `SCSI_IBMVFC_TRACE`. Because the driver uses PowerPC VIO hypervisor calls, meaningful runtime testing requires a pSeries or PowerVM environment with an IBM virtual FC client device.

Runtime signals include successful module load logging with driver version, CRQ partner initialization messages, NPIV login host partition/device/location output, `fc_host` attributes populated with port/node/fabric data, remote ports added after discovery, and SCSI scan completion. Multiqueue testing should verify Channel Enquiry/Setup succeeds, `using_channels` becomes active, and I/O completions arrive through sub-CRQ IRQs.

Failure-path testing should cover partner not ready (`H_CLOSED`), partition migration transport event, link up/down/dead async events, target PLOGI/PRLI retries, BSG passthrough timeout cancellation, SCSI abort/device reset/target reset/host reset, sysfs `nr_scsi_channels` reset behavior, and module remove cleanup with outstanding I/O.
