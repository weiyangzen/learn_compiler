# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_sriov_pf_migration.h

## Purpose
Declares the PF GT migration API used by PF control and userspace-facing migration plumbing.

## Important APIs/data structures
Declares initialization, per-component save/restore functions for GuC/GGTT/MMIO/VRAM packets, total migration size query, migration ring state/free helpers, save bookkeeping helpers, and producer/consumer APIs for save and restore streams. It also defines `XE_GT_SRIOV_PF_MIGRATION_GUC_DATA_MAX_SIZE` as 8 MiB.

## Control flow
Callers initialize per-VF rings, start save bookkeeping, produce packets from PF control, consume them from userspace paths, or feed restore packets back for control-worker processing.

## Dependencies
Forward-declares `xe_gt`, `xe_sriov_packet`, and `enum xe_sriov_packet_type`; implementation depends on packet, GuC, MMIO, and BO migration infrastructure.

## Integration points
Included by PF control and migration userspace code to coordinate streaming migration data.

## Risks
The API exposes both directions of the ring; callers must use the matching save or restore functions to avoid deadlock or packet lifetime bugs.

## Test/build signals
Build catches signature drift with packet and control modules. Runtime validation should cover all packet types and ring saturation.
