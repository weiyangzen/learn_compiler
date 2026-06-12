# Research: sources/linux/drivers/gpu/drm/xe/xe_drm_client.c

## Purpose
`xe_drm_client.c` implements DRM fdinfo accounting for Xe clients. It tracks client-owned internal BOs, reports memory stats per TTM memory type, and reports engine run ticks/capacity according to the DRM client usage stats format.

## Important APIs/data structures
Public APIs are `xe_drm_client_alloc()`, `__xe_drm_client_free()`, `xe_drm_client_add_bo()`, `xe_drm_client_remove_bo()`, and `xe_drm_client_fdinfo()` when `CONFIG_PROC_FS` is enabled. It uses `struct xe_drm_client`, `struct xe_file`, BO client links, DRM memory stats, and per-file `run_ticks`.

## Control flow
Allocation initializes the kref and, with procfs, the BO list lock/list. Public GEM objects are scanned under `file->table_lock`; internal objects are scanned under `client->bos_lock`. If a BO reservation lock cannot be taken with trylock, the code takes a BO reference, drops the list/table lock, locks the BO normally, records stats, then resumes scanning. Run-tick reporting waits for `pending_removal` to reach zero, takes runtime PM and any-engine forcewake, updates each live queue's ticks, reads a GPU timestamp, and prints per-engine-class totals and capacities.

## Dependencies
It depends on DRM print/fdinfo conventions, Xe BO structures, device types, exec queue tick updates, forcewake, GT/hw-engine helpers, runtime PM, and trace support.

## Integration points
DRM file open/close allocates and frees clients. BO creation/destruction calls add/remove for internal memory accounting. `xe_exec_queue_fini()` updates run ticks and wakes fdinfo waiters via `pending_removal`.

## Risks
The scan paths must avoid deadlocks between file object tables, client BO lists, and BO reservation locks. BO references are required when temporarily dropping locks. VF mode suppresses run-tick reporting because timestamp registers are inaccessible. Missing pending-removal waits can undercount queues being destroyed.

## Test/build signals
Build signals differ with `CONFIG_PROC_FS`; without it add/remove are stubs. Runtime signals are `/proc/<pid>/fdinfo` keys, correct memory totals, and cycles/capacity output on non-VF devices.
