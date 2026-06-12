# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_vf.c

## Purpose
Implements GT-level VF SR-IOV operations: GuC VF reset/bootstrap, GuC ABI handshake, VF config queries, PF relay handshake/runtime query, inaccessible register reads, debug printing, and post-migration recovery.

## Important APIs/data structures
Public APIs include reset/bootstrap, GuC version access, config/runtime query, PF connect, migrated event handler, VF init, recovery status, GMDID/GUC IDs/LMEM/scheduler group getters, VF MMIO read/write shims, debug print helpers, and GGTT validity wait/fixup counters. State is stored in `xe_gt_sriov_vf`.

## Control flow
Bootstrap resets GuC VF state and negotiates the GuC ABI. Config queries use VF2GUC single-KLV MMIO requests for GGTT, LMEM, submission resources, scheduler groups, and GMDID. PF connection uses GuC relay handshake, and runtime query paginates PF register snapshots. Migration recovery is queued on migrated events and performs shutdown, RESFIX_START, config/GGTT/LRC/HWSP fixups, rearm, RESFIX_DONE, and submit restart.

## Dependencies
Depends on GuC MMIO and relay ABIs, KLV keys, GGTT/tile SR-IOV storage, GuC submit/CT, IRQ resume, LRC/HWSP helpers, memirq migration detection, CCS rebase, TLB invalidation, and DRM managed memory.

## Integration points
PF service responds to the relay actions used here. Tile VF helpers store GGTT/LMEM. Submit and CT code use recovery pending and valid-GGTT checks during migration.

## Risks
ABI version changes after initial handshake are rejected. Resource reassignment mismatches return `-EREMCHG`. Migration recovery wedges the device on unrecoverable failure and depends on memirq visibility guarantees.

## Test/build signals
Test VF bootstrap against supported/unsupported GuC versions, KLV query failures, PF handshake/runtime pagination, migration requeue paths, debug `resfix_stoppers`, and GGTT fixup wait timeouts.
