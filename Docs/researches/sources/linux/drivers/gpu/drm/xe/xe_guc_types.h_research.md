# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_types.h

## Purpose
`xe_guc_types.h` defines the main `struct xe_guc` and the small manager structs used by GuC submission. It centralizes GuC firmware, logging, CT transport, ADS, power, relay, submission, and hardware config state.

## Important APIs/Data Structures
- `struct xe_guc_db_mgr` tracks GuC doorbell allocation with a count and bitmap, protected by `xe_guc::submission_state.lock`.
- `struct xe_guc_id_mgr` tracks GuC context IDs with bitmap, total, and used counters, also protected by submission lock.
- `struct xe_guc` embeds firmware (`xe_uc_fw`), log, ADS, CT, buffer cache, capture pointer, power conservation state, doorbells, G2G BO state, submission state, hwconfig BO metadata, SR-IOV relay, engine activity, notify register, and firmware init params.
- `submission_state` includes the ID manager, `exec_queue_lookup` xarray, atomic stopped/reset-blocked flags, mutex, enabled/initialized booleans, and finalization waitqueue.

## Control Flow
- GuC initialization fills firmware, ADS, CT, logs, params, and submission structures.
- Submission code allocates IDs through `submission_state.idm`, records queue lookups in the xarray, and uses `submission_state.enabled` to gate GuC actions.
- Cleanup waits for `exec_queue_lookup` to empty before destroying the xarray.

## Dependencies
- Includes GuC-specific types for ADS, buffer cache, CT, engine activity, firmware interface, log, PC, relay, and generic uC firmware state.
- Uses Linux `idr` and `xarray`, plus Xe register definitions.

## Integration Points
- This structure is embedded in the GT uC state and referenced by submission, CT, firmware loading, power, relay, capture, and TLB invalidation code.
- The notify register and params are consumed by firmware initialization and H2G notification paths.
- The submission state lock is the common synchronization point for GuC ID and doorbell management.

## Risks
- Several substructures have implicit locking requirements; using ID or doorbell managers outside `submission_state.lock` risks corruption.
- `submission_state.initialized` distinguishes usable locks from pre-init memory; code must check lifecycle carefully.
- Xarray entries are used by asynchronous GuC messages, so lifetime and cleanup ordering are critical.

## Test/Build Signals
- Build signals are type compatibility across GuC modules.
- Runtime signals include successful GuC firmware load, CT initialization, queue ID allocation/release, finalization waitqueue drain, and SR-IOV relay setup where applicable.
