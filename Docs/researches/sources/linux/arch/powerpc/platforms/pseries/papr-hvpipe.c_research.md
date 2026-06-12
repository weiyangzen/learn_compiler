# Research: sources/linux/arch/powerpc/platforms/pseries/papr-hvpipe.c

## Purpose
Implements the `/dev/papr-hvpipe` userspace interface for PAPR hypervisor pipes. It lets one process per source exchange payloads with an HMC-like source via RTAS send/receive calls, poll for incoming data, react to event interrupts, and suspend/resume the feature around partition migration.

## Important APIs/data structures
- RTAS helpers: `rtas_ibm_receive_hvpipe_msg()`, `rtas_ibm_send_hvpipe_msg()`.
- Per-source state: `struct hvpipe_source_info` from the header, tracked in `hvpipe_src_list`.
- File operations: `papr_hvpipe_handle_read()`, `papr_hvpipe_handle_write()`, `papr_hvpipe_handle_poll()`, `papr_hvpipe_handle_release()`.
- Device ioctl path: `papr_hvpipe_dev_ioctl()`, `papr_hvpipe_dev_create_handle()`.
- Event path: `hvpipe_event_interrupt()`, ordered workqueue callback `papr_hvpipe_work_fn()`.
- Migration hook: `hvpipe_migration_handler()`.

## Control flow
- Init validates firmware capability, allocates a work item/workqueue, enables the HVPIPE event IRQ, registers the misc device, and enables the system parameter backing the feature.
- Userspace opens `/dev/papr-hvpipe` and issues `PAPR_HVPIPE_IOC_CREATE_HANDLE` with a source ID. The driver allocates a `hvpipe_source_info`, ensures exclusivity per source, and returns an anon-inode FD bound to that source.
- Writes validate framing size, build the single-entry HVPIPE buffer-list format in RTAS work areas, and call `ibm,send-hvpipe-msg`.
- Reads require a pending source status set by the interrupt path, emit a `papr_hvpipe_hdr`, then either:
  - drain payload with `ibm,receive-hvpipe-msg`, clearing `HVPIPE_MSG_AVAILABLE`; or
  - report lost connection and clear `HVPIPE_LOST_CONNECTION`.
- `poll()` waits on the per-source waitqueue and returns readable once `hvpipe_status` is set.
- The interrupt handler calls `check-exception`, decodes an HVPIPE event from the RTAS error log, and:
  - wakes the matching waiting source if one exists; or
  - queues background receive work to drain the message so the hypervisor pipe does not remain blocked.
- Release removes the source from the global list and drains any pending unread payload before freeing the source.
- Migration suspend disables userspace access and clears the system parameter; resume attempts to re-enable both.

## Dependencies
- RTAS send/receive/check-exception services and RTAS work-area helpers.
- OF event-source IRQ discovery.
- PAPR sysparm helpers to enable/disable HVPIPE.
- Mobility integration through `hvpipe_migration_handler()`.

## Integration points
- Exposes a misc device plus per-source anon-inode handles to userspace.
- Cooperates with the migration code in `mobility.c`.
- Shares source definitions and migration action enums with `papr-hvpipe.h`.

## Risks
- The hypervisor delivers only one outstanding event until the previous payload is drained, so any missed receive path can stall all sources.
- State is split across interrupt context, workqueue context, and file operations; list locking and release-time drain behavior are critical.
- Feature gating during migration returns `-ENXIO`/`POLLRDHUP`, so userspace must be prepared for transient loss of service.
- Current implementation supports only HMC-format source IDs and a single payload buffer entry.

## Test/build signals
- Successful init logs that HVPIPE is enabled and requires both RTAS functions plus the OF capability property.
- Runtime signals include event IRQ handling, poll wakeups, and migration disable/enable logs.
