# Research: sources/linux/drivers/scsi/ibmvscsi/ibmvscsi.h

## Purpose

This header defines the private state used by the IBM virtual SCSI initiator driver. It captures the constants, CRQ queue state, per-request event objects, event-pool storage, host recovery action enum, and adapter-wide host data shared across the implementation in `ibmvscsi.c`.

## Important APIs and Data Structures

- `MAX_INDIRECT_BUFS` limits how many SRP direct descriptors can fit inline in an SRP command's additional data alongside the indirect descriptor.
- Driver defaults include `IBMVSCSI_MAX_REQUESTS_DEFAULT`, `IBMVSCSI_CMDS_PER_LUN_DEFAULT`, `IBMVSCSI_MAX_SECTORS_DEFAULT`, `IBMVSCSI_MAX_CMDS_PER_LUN`, and `IBMVSCSI_MAX_LUN`.
- `struct crq_queue` owns the registered CRQ page: message array, queue size, current index, DMA token, and spinlock.
- `struct srp_event_struct` is the main per-command context. It stores the DMA-visible transfer IU, Linux `scsi_cmnd`, list linkage, completion callbacks, CRQ descriptor, owning host, free-state atomic, local IU, timer, synchronous command completion, and optional external indirect descriptor table.
- `struct event_pool` owns arrays of event structures and coherent IU storage. The `next` field implements a round-robin free search.
- `enum ibmvscsi_host_action` expresses asynchronous host work: none, reset, re-enable, and unblock.
- `struct ibmvscsi_host_data` is the adapter instance state attached to `Scsi_Host`: global list linkage, request limit, migration state, device pointer, event pool, CRQ queue, tasklet, sent list, work thread, wait queue, MAD buffers, capabilities, and DMA addresses.

## Control Flow

The header itself has no executable flow, but its structures define the driver lifecycle. Probe allocates and initializes `ibmvscsi_host_data`, then populates `crq_queue` and `event_pool`. Queuecommand obtains `srp_event_struct` entries from the pool, places them on `hostdata->sent`, and recovers them when CRQ responses arrive. Recovery code sets `hostdata->action` and wakes the work thread, which decides whether to reset, re-enable, or unblock the host.

## Dependencies

The header depends on Linux list, completion, interrupt, and type definitions plus `<scsi/viosrp.h>` for SRP and VIOSRP IU/CRQ layouts. It forward-declares `struct scsi_cmnd` and `struct Scsi_Host` to avoid pulling full SCSI host definitions into every includer.

## Integration Points

- `struct ibmvscsi_host_data` is the bridge between VIO device state and the Linux SCSI host private area.
- `struct srp_event_struct` integrates SCSI command callbacks, CRQ correlation, DMA-visible SRP payloads, and timer-based internal recovery.
- MAD adapter info and capabilities fields connect initiator setup to the VIOSRP management protocol.

## Risks

- The event-pool free tracking uses atomics but relies on external locking for selection. Misuse outside the expected host lock can lead to double allocation or double free.
- `MAX_INDIRECT_BUFS` is tied to SRP IU layout. Changing SRP structures or additional-data use can invalidate the inline descriptor capacity assumption.
- `srp_event_struct` contains both local and DMA-visible IUs; confusing `iu`, `xfer_iu`, and `sync_srp` can introduce stale data or incorrect response parsing.
- Host action state is simple and single-valued, so concurrent reset, re-enable, and unblock requests must be serialized carefully by callers.

## Test and Build Signals

- The primary build signal is successful compilation of `ibmvscsi.c`, which exercises all declarations in this header.
- Runtime validation should include event allocation/free under queue pressure, large scatter-gather requests that require external indirect descriptors, and reset/re-enable transitions using `ibmvscsi_host_data.action`.
- Structure layout compatibility is indirectly tested by successful SRP login, command completion, and MAD exchange with a virtual SCSI server.
