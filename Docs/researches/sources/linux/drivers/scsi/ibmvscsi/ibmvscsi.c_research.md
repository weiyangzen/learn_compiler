# Research: sources/linux/drivers/scsi/ibmvscsi/ibmvscsi.c

## Purpose

This file implements the IBM Power virtual SCSI client/initiator driver. It presents a Linux `Scsi_Host` for virtual SCSI devices exposed through the VIO bus and communicates with the hosting partition using VIOSRP command/response queue (CRQ) messages carrying SRP information units. The driver maps normal Linux SCSI commands into SRP commands, sends them through hypervisor CRQ calls, handles SRP responses, and performs adapter reset, re-enable, login, migration, and error-recovery workflows.

## Important APIs and Data Structures

- Module parameters tune addressing and recovery behavior: `max_id`, `max_channel`, `init_timeout`, `max_requests`, `fast_fail`, and `client_reserve`.
- `struct scsi_host_template driver_template` exposes the driver to the SCSI midlayer through `queuecommand`, error handlers, device configuration, queue-depth changes, and host reset.
- `struct vio_driver ibmvscsi_driver` binds to VIO devices with compatible tuple `vscsi` / `IBM,v-scsi`.
- `struct crq_queue` is allocated as one page of `struct viosrp_crq` entries and registered with firmware through `H_REG_CRQ`.
- `struct event_pool` and `struct srp_event_struct` provide preallocated request state, DMA-coherent SRP IU storage, command callbacks, CRQ metadata, timers, and optional external indirect descriptor lists.
- SRP setup uses `struct srp_cmd`, `struct srp_login_req`, MAD capability and adapter-info IUs from `<scsi/viosrp.h>`.

## Control Flow

Probe starts in `ibmvscsi_probe()`: allocate a `Scsi_Host`, initialize `ibmvscsi_host_data`, map persistent MAD buffers, start a work thread, register the CRQ queue, allocate the event pool, add the SCSI host, create an SRP remote port, send an init CRQ, wait for login-derived request credits, then scan the host.

Command submission enters `ibmvscsi_queuecommand_lck()`. It obtains an event from the pool, builds an SRP command IU, translates Linux SCSI LUN addressing with `lun_from_dev()`, maps data through `map_data_for_srp_cmd()`, fills direct or indirect SRP descriptors, and sends the event with `ibmvscsi_send_srp_event()`. The send path decrements the request limit, reserves final credits for abort/reset traffic, copies the IU into DMA storage, places the event on `hostdata->sent`, optionally arms a timer, and sends the CRQ through `H_SEND_CRQ`.

Interrupts call `ibmvscsi_handle_event()`, which disables VIO interrupts and schedules `ibmvscsi_task()`. The tasklet drains valid CRQ entries with `crq_queue_next_crq()`, calls `ibmvscsi_handle_crq()`, invalidates entries, and re-enables interrupts. Normal command responses validate the returned correlation token, restore request credits, run the event callback such as `handle_cmd_rsp()`, remove the event from `sent`, and free it.

Initialization is CRQ-driven. Init messages lead to `init_adapter()`, which issues SRP login plus MAD adapter-info, capabilities, and fast-fail negotiation. `login_rsp()` updates `request_limit` from the target and wakes the work thread to unblock SCSI requests.

Recovery runs through `ibmvscsi_reset_host()`, `purge_requests()`, and `ibmvscsi_work()`. Transport events may trigger reset or re-enable actions, including client migration handling. Error handlers build SRP task-management commands for abort and device reset, and host reset schedules connection reset work.

## Dependencies

The file depends on Linux DMA APIs, VIO firmware interfaces, Power hypervisor calls, tasklets, timers, kthreads, SCSI midlayer APIs, and SRP transport helpers. It includes `ibmvscsi.h`, which defines the local queue, event, and host data structures. It relies on `<scsi/viosrp.h>` for VIOSRP/SRP layout and on `<scsi/scsi_transport_srp.h>` for SRP transport registration.

## Integration Points

- VIO integration is through `vio_register_driver()`, CRQ hypercalls (`H_REG_CRQ`, `H_SEND_CRQ`, `H_FREE_CRQ`, `H_ENABLE_CRQ`), VIO interrupts, and desired-DMA reporting.
- SCSI midlayer integration is via `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, `scsi_done()`, error handlers, and queue-depth/device configuration callbacks.
- SRP transport integration is via `srp_attach_transport()`, `srp_rport_add()`, `srp_remove_host()`, and `srp_timed_out`.
- Sysfs host attributes expose virtual host location, name, SRP version, partition identity, MAD version, OS type, and a placeholder `config` attribute.

## Risks

- Request credit accounting is concurrency-sensitive. Incorrect `request_limit` updates can overrun target credits or starve recovery commands.
- CRQ valid-bit ordering depends on memory barriers (`rmb()`, `mb()`) and careful interrupt/tasklet sequencing.
- DMA descriptor setup has several edge cases: external indirect tables, scatterlist counts beyond `MAX_INDIRECT_BUFS`, DMA mapping failures, and unsupported bidirectional commands.
- Returned CRQ correlation tokens are cast back to event pointers, so stale or duplicate responses must be rejected reliably.
- Reset and migration handling purges in-flight commands and may requeue or fail them depending on transport event format, which can affect upper-layer retry behavior.

## Test and Build Signals

- Build coverage comes from enabling the IBM virtual SCSI initiator driver on a Power/VIO capable Linux configuration.
- Runtime probe success should show successful CRQ registration, SRP login, request limit establishment, SRP remote-port registration, and host scan.
- Useful negative-path signals include log messages for CRQ send errors, invalid returned correlation tokens, login rejection, DMA mapping failures, and timeout-triggered connection reset.
- Exercise should include normal read/write I/O, SCSI abort/device reset/host reset paths, suspend/resume interrupt kick, partner restart, and client migration or CRQ closed events.
