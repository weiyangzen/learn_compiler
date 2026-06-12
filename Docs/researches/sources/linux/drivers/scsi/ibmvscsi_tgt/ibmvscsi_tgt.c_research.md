# Research: sources/linux/drivers/scsi/ibmvscsi_tgt/ibmvscsi_tgt.c

## Purpose

This file implements the IBM virtual SCSI target, exposed as a Linux target-core fabric named `ibmvscsis`. It accepts virtual SCSI clients over VIO CRQ queues, handles VIOSRP initialization and management datagrams, processes SRP login/logout, submits SCSI CDBs and task-management requests to target core, transfers data using `H_COPY_RDMA`, and sends SRP responses back to the client.

## Important APIs and Data Structures

- `struct scsi_info` is the target adapter instance. It tracks state/flags, command queues, DMA windows, command pool, response credits, client information, CRQ queue, timer, VIO device, SRP target pool, target-core port, tasklet, and workqueue.
- `struct ibmvscsis_cmd` is the per-command object embedding `struct se_cmd`, its `iu_entry`, response metadata, work item, sense buffer, command type, flags, and abort relationship.
- `struct ibmvscsis_tport` and `struct ibmvscsis_nexus` connect the VIO adapter to target core's WWN, TPG, and session model.
- The global `target_core_fabric_ops ibmvscsis_ops` binds target-core callbacks such as `write_pending`, `queue_data_in`, `queue_status`, `queue_tm_rsp`, fabric WWN/TPG creation, and TPG enablement.
- Hypervisor wrappers from the header (`h_send_crq`, `h_copy_rdma`, `h_reg_crq`, `h_free_crq`, `h_vioctl`) provide transport operations.

## Control Flow

Module init calls `ibmvscsis_get_system_info()`, registers a device class, registers the target fabric template, then registers the VIO driver. Probe allocates `scsi_info`, reads local and remote DMA windows, inserts the adapter into the global list, allocates SRP IU buffers and command objects, initializes locking/timers, creates and registers the CRQ command queue, maps a helper page, prepares a tasklet and workqueue, requests the VIO IRQ, and enters `WAIT_ENABLED`.

TPG enablement calls `ibmvscsis_enable_change_state()` under the interrupt lock. That path opens or reopens the CRQ and moves the adapter toward `WAIT_CONNECTION`. Init CRQs are handled by `ibmvscsis_init_msg()`, which obtains partner information and exchanges init or init-complete messages. After initialization, MADs exchange empty-IU, adapter-info, capabilities, and fast-fail information.

Interrupts enter `ibmvscsis_interrupt()`, which disables VIO interrupts and schedules `ibmvscsis_handle_crq()`. The tasklet drains CRQ entries, observes stop states, and dispatches through `ibmvscsis_parse_command()`. SRP commands call `ibmvscsis_srp_cmd()`: the CRQ IU is copied from client memory with `ibmvscsis_copy_crq_packet()`, the opcode is classified, and work is queued for CDBs or task-management requests.

Worker execution enters `ibmvscsis_scheduler()`. SCSI CDBs are parsed in `ibmvscsis_parse_cmd()`, descriptor direction and data length are extracted with `srp_get_desc_table()`, task attributes are translated, and `target_submit_cmd()` hands the request to target core. Task management uses `ibmvscsis_parse_task()` and `target_submit_tmr()`.

Target-core callbacks complete commands. `ibmvscsis_write_pending()` pulls WRITE data from the client into target-core buffers with `srp_transfer_data()` and `ibmvscsis_rdma()`. `ibmvscsis_queue_data_in()` pushes READ data to the client and builds an SRP response. `ibmvscsis_queue_status()` and `ibmvscsis_queue_tm_rsp()` build status responses. `ibmvscsis_release_cmd()` moves completed commands to `waiting_rsp` and `ibmvscsis_send_messages()` sends CRQ response notifications while returning command resources.

Disconnect and recovery are centralized in `ibmvscsis_post_disconnect()` and `ibmvscsis_disconnect()`. These state-machine paths wait for active/scheduled commands to idle when necessary, free command queues, unregister CRQs, reset queue state, and complete removal waits.

## Dependencies

The file depends on Linux target core, configfs fabric plumbing, VIO devices, Power hypervisor calls, Open Firmware properties, DMA APIs, tasklets, high-resolution timers, workqueues, and SCSI/SRP protocol definitions. It includes `ibmvscsi_tgt.h` and uses helper functions from `libsrp.c`.

## Integration Points

- VIO bus integration is via `vio_driver`, `request_irq()`, `vio_enable_interrupts()`, `vio_disable_interrupts()`, CRQ registration, and device-tree attributes.
- Target-core integration is via `target_register_template()`, `core_tpg_register()`, `target_setup_session()`, `target_submit_cmd()`, `target_submit_tmr()`, and response callbacks.
- Client protocol integration is through VIOSRP init messages, MADs, SRP login/logout, SRP command and task-management IUs, CRQ response notifications, and RDMA windows.
- Sysfs/class integration exposes `system_id`, `partition_number`, and per-adapter `unit_address`.

## Risks

- The adapter state machine is broad and flag-heavy. Incorrect transitions around `WAIT_ENABLED`, `WAIT_CONNECTION`, `SRP_PROCESSING`, `WAIT_IDLE`, `UNCONFIGURING`, and error-disconnect states can strand queues or race removal.
- CRQ processing must combine interrupt disabling, tasklet polling, queue valid-bit invalidation, and memory barriers correctly.
- RDMA error handling is critical. `H_PERMISSION`, source/destination parameter failures, or a closed client response queue can require disconnect and command cleanup.
- Response credit accounting uses `request_limit`, `debit`, and `credit`; mismatches can either reject valid clients or let clients exceed available command resources.
- Target-core abort ordering is delicate: `DELAY_SEND` and `abort_cmd` ensure abort responses are ordered relative to the aborted command.
- Several paths run under `intr_lock`; invoking blocking work, target-core calls, or hypervisor calls under the wrong context would be hazardous.

## Test and Build Signals

- Build coverage requires `CONFIG_SCSI_IBMVSCSIS` and target-core support; module initialization should register the `ibmvscsis` fabric and the VIO driver.
- Probe signals include successful DMA-window parsing, SRP target allocation, command pool allocation, CRQ creation, IRQ registration, and state `WAIT_ENABLED`.
- Runtime validation should cover TPG creation/enabling through configfs, SRP login success/rejection, MAD adapter-info/capability exchange, normal READ and WRITE data transfer, task-management abort/LUN reset, logout, client disconnect, queue reset, and removal while commands are active.
- Diagnostic logs around `h_copy_rdma`, `h_send_crq`, invalid CRQ formats, invalid SRP descriptor formats, and response queue timeout are key failure signals.
