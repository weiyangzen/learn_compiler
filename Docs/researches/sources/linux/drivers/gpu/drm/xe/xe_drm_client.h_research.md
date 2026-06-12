# Research: sources/linux/drivers/gpu/drm/xe/xe_drm_client.h

## Purpose
`xe_drm_client.h` defines the small per-client accounting object and its public refcount/accounting helpers.

## Important APIs/data structures
`struct xe_drm_client` contains a `kref`, client ID, and procfs-only BO list protected by `bos_lock`. Inline helpers `xe_drm_client_get()` and `xe_drm_client_put()` manage the kref. Declared functions allocate/free clients, emit fdinfo, and add/remove BOs. Without `CONFIG_PROC_FS`, BO add/remove become no-op inline stubs.

## Control flow
The header only defines inline refcount transitions. `xe_drm_client_put()` calls `kref_put()` with `__xe_drm_client_free()` as the release callback.

## Dependencies
It includes Linux kref, list, pid, RCU, scheduler, and spinlock headers. It forward-declares DRM file/printer and `struct xe_bo`.

## Integration points
`struct xe_file` embeds a pointer to this client object. BO allocation and destruction sites use the add/remove APIs to participate in fdinfo memory accounting when procfs support exists.

## Risks
Callers must not use `xe_drm_client_get()` on a NULL or already-freed client. Conditional procfs stubs mean memory accounting code must tolerate the feature being compiled out.

## Test/build signals
Build coverage includes both procfs and non-procfs configurations. Runtime signals are fdinfo memory output and absence of BO-list overhead when procfs is disabled.
