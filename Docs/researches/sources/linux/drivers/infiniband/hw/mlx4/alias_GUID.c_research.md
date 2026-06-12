# Research: sources/linux/drivers/infiniband/hw/mlx4/alias_GUID.c

## Purpose
This file manages the mlx4 SR-IOV alias GUID service. The master driver tracks desired GUIDInfo records, submits SA GUIDInfo set/delete queries, caches applied GUIDs, retries declined records, and notifies VFs about GUID and port-state changes.

## Important APIs/data structures
- `mlx4_ib_init_alias_guid_service()` initializes per-port alias GUID state, SA client, ordered workqueues, and invalid records.
- `mlx4_ib_destroy_alias_guid_service()` cancels work, cancels outstanding SA queries, waits for callbacks, destroys workqueues, and unregisters the SA client.
- `mlx4_ib_slave_alias_guid_event()` records required GUID add/delete state for a slave and schedules work.
- `mlx4_ib_update_cache_on_guid_change()` and `mlx4_ib_notify_slaves_on_guid_change()` consume GUIDInfo data and update VF cache/notifications.
- `struct mlx4_alias_guid_work_context` and `struct mlx4_next_alias_guid_work` carry asynchronous SA query context and selected records.

## Control flow
Initialization marks records as deleted, optionally clears admin GUIDs for SM assignment, invalidates records, and creates one ordered workqueue per port. Slave events update the target record, set the component mask, reset retry schedule, and queue work. Work selects the idle record with the earliest `time_to_run`, splits set versus delete operations, and sends `ib_sa_guid_info_rec_query()`. The callback validates the response, marks entries applied or declined, updates retry backoff, notifies slaves when cache and hardware values match, and reschedules the next pending record. Destruction cancels work and all in-flight SA queries before freeing the service.

## Dependencies
The file depends on RDMA SA, MAD/SMI/cache helpers, mlx4 SR-IOV state, admin GUID storage, VF event generation, port-state calculation helpers, spinlocks, completions, delayed work, and workqueues.

## Integration points
The service is used only by an mlx4 master in SR-IOV mode. It integrates with GUIDInfo MAD snooping/update paths, admin GUID configuration, slave port-state events, and VF EQE generation.

## Risks
The asynchronous callback and destroy path coordinate through callback lists, completions, `sa_query` nulling, and multiple spinlocks; ordering mistakes can leak or use-after-free contexts. Retry scheduling uses per-entry exponential backoff capped at 60 seconds. The first GUID entry is hardware-owned and skipped. The service silently does nothing on non-master devices.

## Test/build signals
Build requires RDMA SA support and mlx4 SR-IOV structures. Runtime signals include alias GUID workqueues being created, SA queries completing, declined records retrying, `mlx4_gen_guid_change_eqe()` reaching slaves, and clean module unload with no outstanding callbacks.
