# Research: sources/linux/drivers/scsi/xen-scsifront.c

## Purpose
Implements the Xen paravirtual SCSI frontend driver. It presents a Linux SCSI host to the guest and exchanges requests, responses, grants, and hotplug state with a Xen backend through xenbus, shared rings, event channels, and grant tables.

## Important APIs/Data Structures
Core structures are `struct vscsifrnt_info` for host/ring/xenbus state and `struct vscsifrnt_shadow` for each in-flight request. Important entry points include `scsifront_queuecommand`, `map_data_for_request`, `scsifront_irq_fn`, `scsifront_action_handler`, `scsifront_probe`, `scsifront_resume`, `scsifront_suspend`, and `scsifront_backend_changed`. The SCSI contract is `scsifront_sht`; the xenbus contract is `scsifront_driver`.

## Control Flow
Probe allocates a SCSI host, initializes a shared ring, publishes `ring-ref` and `event-channel`, requests a late-EOI IRQ, and moves the frontend to `Initialised`. When the backend connects, the driver reads backend scatter/gather capability and adds LUNs from xenstore. Queueing maps request pages to grant references, allocates a ring request id, writes a `vscsiif_request`, and notifies the backend. The IRQ thread drains ring responses, converts Xen result fields into SCSI result bytes, copies sense data, releases grants, frees request ids, and completes commands. Suspend pauses new callers and waits for in-flight entry sections; resume finishes pending commands, rebuilds the ring, and reconnects.

## Dependencies
Depends on Xen domain detection, xenbus, event channels, grant tables, Xen vscsi interface definitions, SCSI midlayer, block request timeouts, wait queues, spinlocks, bitmaps, and runtime host locking.

## Integration Points
Registers as xenbus frontend id `vscsi` with alias `xen:vscsi`. It integrates with xenstore `vscsi-devs/*` state for LUN add/remove/readd, the SCSI midlayer for command and EH callbacks, and Xen backend feature negotiation through `feature-sg-grant`.

## Risks
Grant lifetime and ring id accounting are critical; backend misuse can force `STATE_ERROR`. Hotplug state changes rely on xenstore paths and the `curr` marker used by `sdev_configure`/`sdev_destroy`. Ring drain has an unbounded response loop with explicit `cond_resched`. Suspend/resume must avoid submitting requests while the ring is being torn down. Large scatter/gather requests require extra granted segment tables and can fail with `-E2BIG` or `-ENOMEM`.

## Test/Build Signals
Build needs Xen frontend, SCSI, grant-table, event-channel, and vscsi interface headers. Runtime coverage should include Xen and non-Xen init, backend connect/close/reconfigure, LUN hotplug, normal read/write commands, sense data, abort/reset EH, SG grant feature negotiation, suspend/resume, and backend error injection.
