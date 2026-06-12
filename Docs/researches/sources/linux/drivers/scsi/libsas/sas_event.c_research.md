# Research: sources/linux/drivers/scsi/libsas/sas_event.c

## Purpose

`sas_event.c` provides the event scheduling layer for libsas. It allocates, queues, defers, drains, and dispatches PHY and port events onto libsas workqueues while coordinating with host registration, runtime PM, suspend/resume, and discovery revalidation state.

## Important APIs/Data Structures

- Work queueing: `sas_queue_work()`, internal `sas_queue_event()`, and `sas_queue_deferred_work()`.
- Drain control: `__sas_drain_work()` and exported `sas_drain_work()`.
- Revalidation gating: `sas_disable_revalidation()` and `sas_enable_revalidation()`.
- Event submission: `sas_notify_port_event()` and `sas_notify_phy_event()`.
- Worker dispatchers: internal `sas_port_event_worker()` and `sas_phy_event_worker()`.
- State is held in `struct sas_ha_struct` flags (`SAS_HA_REGISTERED`, `SAS_HA_DRAINING`, `SAS_HA_RESUMING`, `SAS_HA_ATA_EH_ACTIVE`), `ha->event_q`, `ha->disco_q`, `ha->defer_q`, `struct asd_sas_event`, and `struct sas_work`.

## Control Flow

Port and PHY notifications allocate an event object, take a runtime PM reference, initialize the work item with the appropriate worker, optionally defer it if the host is resuming and the PHY is not suspended, and queue it through `sas_queue_event()`. Worker functions index into `sas_port_event_fns` or `sas_phy_event_fns`, execute the event-specific handler, drop the runtime PM reference, and free the event.

`sas_queue_work()` prevents work from being accepted before host registration. During draining, it links pending work onto `ha->defer_q` instead of submitting it to the workqueue. `__sas_drain_work()` sets the draining bit, flushes submitters via the host lock, drains both event and discovery workqueues, clears the draining bit, and requeues deferred work.

ATA EH can temporarily disable revalidation with `sas_disable_revalidation()`. `sas_enable_revalidation()` clears the ATA EH active flag and converts pending per-port revalidation bits into broadcast-received port events when the port still has PHYs.

## Dependencies

This file depends on libsas internal event allocation/free helpers, event function tables declared elsewhere in libsas, kernel workqueues, spinlocks, mutexes, runtime PM reference helpers, and SCSI host structures.

## Integration Points

- Low-level SAS drivers call `sas_notify_port_event()` and `sas_notify_phy_event()` when hardware reports link, port, or PHY changes.
- Discovery code receives revalidation and discovery events through the event function tables and discovery workqueue.
- ATA EH uses `sas_disable_revalidation()` and `sas_enable_revalidation()` to avoid topology revalidation during SATA recovery.
- Host teardown or quiesce paths call `sas_drain_work()` to synchronize outstanding libsas work.

## Risks

- Runtime PM get/put pairing relies on every queued or failed event reaching the matching put/free path.
- Deferred work must not be queued twice; `drain_node` list state is used to suppress duplicates during draining.
- Revalidation deferral during ATA EH depends on pending bits and broadcast event synthesis. Lost bits could miss topology changes; repeated synthesis could cause unnecessary rediscovery.
- `sas_queue_work()` silently refuses events when the host is not registered, so callers must tolerate dropped events during teardown.
- Draining both event and discovery queues while submitters are active requires correct host lock synchronization to avoid racing new work.

## Test/Build Signals

- Build success confirms event table declarations and libsas internal types are consistent.
- Runtime signals include port/PHY events triggering discovery/revalidation, no runtime PM reference leaks under failed allocation/queueing, and no work use-after-free during host removal.
- Suspend/resume tests should show events for new PHYs deferred until resume handling permits them.
- ATA EH tests should show revalidation postponed and then replayed via broadcast events.
