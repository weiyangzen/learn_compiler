# Research: sources/linux/drivers/gpu/drm/xe/xe_ggtt.c

## Purpose
`xe_ggtt.c` implements the Global Graphics Translation Table allocator and mapper for privileged/global GPU address space. It manages per-tile GGTT address ranges, PTE encoding, BO mappings, scratch clearing, invalidation, delayed removals, and SR-IOV VF assignment/save/restore helpers.

## Important APIs/data structures
Public APIs include `xe_ggtt_alloc()`, `xe_ggtt_init_early()`, `xe_ggtt_init_kunit()`, `xe_ggtt_init()`, node insertion/removal/transform helpers, BO insert/remove/map restore, hole dump/print helpers, PTE flag/read helpers, node address/size helpers, and PCI-IOV save/load/assign helpers. Internal structures are `struct xe_ggtt`, `struct xe_ggtt_node`, and `struct xe_ggtt_pt_ops`.

## Control flow
Early init determines the usable GGTT start/size from WOPCM/GSM or VF provisioning, maps GSM, sets 64K and PTE-op flags, creates a workqueue, initializes `drm_mm`, and marks the GGTT online. Regular init creates a scratch BO and clears all free holes to scratch/zero, then invalidates GT TLBs. BO insertion validates the BO, creates a node, inserts it into `drm_mm`, encodes PTE flags using PAT/cache mode, writes PTEs from system SG or VRAM resources, and optionally invalidates. Removal clears PTEs and removes the `drm_mm` node immediately if runtime PM is active or queues work otherwise. Invalidation reads an MMIO register as a barrier and invalidates primary/media GT GGTT TLBs.

## Dependencies
The file depends on DRM managed allocation and `drm_mm`, PCI config, KUnit visibility, fault injection, MMIO, GTT/GT registers, BO/resource cursors, PM, SR-IOV tile helpers, TLB invalidation, workarounds, PAT indices, and WOPCM sizing.

## Integration points
GuC, display, BO pinning, migration, VF provisioning, and suspend/resume mapping restore use GGTT APIs. BOs store per-tile `ggtt_node` pointers populated here.

## Risks
GGTT start is offset from WOPCM, so callers passing absolute ranges need normalization. Delayed removal relies on runtime PM and workqueue teardown ordering. PTE loops use `end = start + size - 1`, so size/alignment assumptions matter. Workaround 22019338487 requires dummy writes after CPU GGTT writes.

## Test/build signals
KUnit can initialize a synthetic GGTT. Runtime signals include probe success, GGTT hole dumps, BO GGTT insert/remove behavior, TLB invalidation warnings, and VF save/load errors (`-ENOENT`, `-EINVAL`, `-EPERM`).
