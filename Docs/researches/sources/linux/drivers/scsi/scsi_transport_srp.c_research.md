# Research: sources/linux/drivers/scsi/scsi_transport_srp.c

## Purpose

This file implements the SCSI RDMA Protocol (SRP) transport class glue used by SRP low-level drivers. It publishes SRP host and remote-port transport attributes, manages `struct srp_rport` lifetime, and coordinates reconnect, fast I/O failure, and device-loss behavior for SCSI targets reachable through an SRP transport.

## Important APIs/data structures

- `struct srp_host_attrs` stores per-host transport data, currently an atomic `next_port_id` used to generate remote-port names.
- `struct srp_internal` embeds `struct scsi_transport_template`, keeps the low-level `struct srp_function_template *f`, and owns host/rport transport attribute containers.
- Exported transport APIs include `srp_attach_transport()`, `srp_release_transport()`, `srp_rport_add()`, `srp_rport_del()`, `srp_remove_host()`, `srp_stop_rport_timers()`, `srp_start_tl_fail_timers()`, `srp_reconnect_rport()`, `srp_timed_out()`, `srp_tmo_valid()`, `srp_parse_tmo()`, `srp_rport_get()`, and `srp_rport_put()`.
- Sysfs attributes expose `port_id`, `roles`, `state`, `reconnect_delay`, `failed_reconnects`, `fast_io_fail_tmo`, `dev_loss_tmo`, and optionally `delete`, depending on the function template.

## Control flow

Module init registers the SRP host and remote-port transport classes. `srp_attach_transport()` allocates an `srp_internal`, registers host and rport containers, and conditionally installs rport attributes based on low-level driver capabilities.

Remote ports are created with `srp_rport_add()`: allocate and initialize `struct srp_rport`, copy identifiers, initialize delayed works, set default timeout values from the function template, name the device, then call transport/device registration helpers. Removal runs through `srp_rport_del()` or `srp_remove_host()`, which remove transport state and drop device references.

Failure handling is timer driven. `srp_start_tl_fail_timers()` transitions a running rport to `SRP_RPORT_BLOCKED`, blocks SCSI targets, and starts reconnect, fast-fail, and device-loss delayed works as configured. `srp_reconnect_work()` calls `srp_reconnect_rport()` and backs off repeated reconnect failures. A successful reconnect cancels fail timers, restores the rport to running, unblocks targets, and repairs devices left offline by error handling. Fast-fail transitions to `SRP_RPORT_FAIL_FAST` and optionally asks the low-level driver to terminate I/O. Device-loss transitions to `SRP_RPORT_LOST` and invokes the low-level `rport_delete()`.

## Dependencies

The file depends on SCSI core types and transport infrastructure from `scsi_cmnd.h`, `scsi_device.h`, `scsi_host.h`, `scsi_transport.h`, and `scsi_transport_srp.h`. It uses generic device-model registration, transport containers, delayed work on `system_long_wq`, mutexes, reference counting, and SCSI target block/unblock helpers.

## Integration points

Low-level SRP drivers integrate by passing a `struct srp_function_template` to `srp_attach_transport()` and storing the returned `scsi_transport_template` in their host template. The SCSI error path can call `srp_reconnect_rport()` or use `srp_timed_out()` as a timeout callback. Userspace integrates through generated SRP remote-port sysfs attributes, including timeout tuning and optional deletion.

## Risks

Timeout validation is central: invalid combinations can leave commands blocked indefinitely or fail I/O too slowly for multipath. State transitions are intentionally constrained, so callers that manipulate timers or reconnect paths out of order can hit `-EINVAL` or leave targets blocked. Reconnect resource ownership is subtle because `srp_reconnect_rport()` blocks queueing but does not drain or abort outstanding commands; low-level reconnect implementations must handle that. Timer teardown requires caller-held references as documented by `srp_stop_rport_timers()`.

## Test/build signals

Useful build signals are successful compilation of this transport with SRP low-level drivers and no missing transport-class symbols. Runtime signals include presence of `/sys/class/srp_remote_ports` attributes, correct transitions through `running`, `blocked`, `fail-fast`, and `lost`, reconnect work logging failed attempts, and SCSI devices unblocking after successful reconnect. Timeout sysfs writes should reject invalid combinations through `srp_tmo_valid()`.
