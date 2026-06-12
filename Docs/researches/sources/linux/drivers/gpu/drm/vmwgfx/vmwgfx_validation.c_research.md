# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_validation.c

## Purpose
This file implements per-command-submission validation for vmwgfx resources and buffer objects. It collects referenced objects, merges duplicates, reserves resources and BOs, validates placements/backing stores, tracks dirty state and backup-buffer switches, and commits or rolls back reservations.

## Important APIs/data structures
`struct vmw_validation_bo_node` wraps `ttm_validate_buffer`, duplicate-hash metadata, and coherent dirty tracker counts. `struct vmw_validation_res_node` stores a referenced resource, optional new backup BO/offset, reservation state, dirty-set information, duplicate hash metadata, and caller-private storage. The exported API includes memory allocation/preload helpers, add-resource/add-BO helpers, prepare/revert/done orchestration, dirty and backup-switch registration, hash dropping, and BO backoff.

## Control flow
Callers initialize `struct vmw_validation_context`, add resources and BOs, optionally register dirty state or backup switches, then call `vmw_validation_prepare()`. Preparation optionally locks a resource mutex, reserves resources, adds their backup BOs, reserves BOs with TTM ww reservation, validates BO placement, and validates resources. On command failure `vmw_validation_revert()` backs off BOs, unreserves resources without committing changes, unlocks, and unreferences all lists. On success `vmw_validation_done()` fences BOs, unreserves resources while committing dirty/backup changes, unlocks, and frees validation memory.

## Dependencies
The file depends on vmwgfx BO/resource internals, TTM execbuf utilities, ww mutex reservation, Linux hash/list APIs, vmwgfx dirty tracking, and optional `vmw_sw_context` hash tables for duplicate detection.

## Integration points
Execbuf validation, KMS updates, resource binding, and surface dirty handling all use this context to ensure resources and backing BOs are reserved and hardware-visible before commands are submitted.

## Risks
Reservation order is critical: context and cotable resources are ordered before general resources when MOBs exist. The single resource mutex is acknowledged as a coarse mechanism and can affect lock ordering. Duplicate merging must correctly update first-use and dirty state. Coherent backup-buffer switching must balance dirty tracker adds/releases across failure paths.

## Test/build signals
Build signals include vmwgfx with TTM execbuf utilities. Runtime tests should cover duplicate resources, interrupted waits, BO busy failures, validation failure rollback, coherent surface backup switches, dirty set/clear commits, and command submission success with fencing.
