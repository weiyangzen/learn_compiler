# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_types.h

## Purpose

This header defines the core `struct xe_gt` type and related GT-wide enums, masks, and conversion helpers. It centralizes the data model for a Graphics Technology unit: hardware identity, MMIO, power management, microcontrollers, engines, topology, steering, workarounds, user-visible engine state, and observability subsystems.

## Important APIs/Data Structures

- `enum xe_gt_type` distinguishes uninitialized, main, and media GTs.
- `enum xe_gt_eu_type` records whether topology EU masks represent SIMD8 or SIMD16 units.
- `XE_MAX_DSS_FUSE_REGS`, `XE_MAX_DSS_FUSE_BITS`, `XE_MAX_EU_FUSE_BITS`, and `XE_MAX_L3_BANK_MASK_BITS` define topology bitmap capacities.
- `xe_dss_mask_t`, `xe_eu_mask_t`, and `xe_l3_bank_mask_t` are fixed-size bitmap arrays used throughout GT topology handling.
- `enum xe_steering_type` classifies MCR/register steering domains such as L3 bank, node, DSS, GAM1, and implicit steering.
- `gt_to_tile()` and `gt_to_xe()` are `_Generic` helpers that preserve constness while navigating from GT to tile/device.
- `struct xe_gt` is the central container. Relevant fields include `info`, `mmio`, `pm.fw`, SR-IOV state, reset worker, TLB invalidation, `uc`, engine arrays, default LRCs, `fuse_topo`, steering targets, locks, workaround/tuning bitmaps, and user engine summaries.

## Control Flow

This file does not implement functions, but it shapes control flow elsewhere by defining ownership and state layout. Initialization code fills `info`, `mmio`, `pm`, `uc`, `hw_engines`, and `fuse_topo`; runtime paths use the same object for submission, reset, power management, register steering, and debug capture. The `gt_to_*` macros are used heavily in implementation files to recover the parent device without embedding separate backpointers in every subsystem object.

## Dependencies

The header includes many subsystem type headers: device, forcewake, GT idle, SR-IOV PF/VF, stats, hardware engines, fences, OA, register save/restore, suballocation, TLB invalidation, and microcontroller types. This makes it a high-fanout structural header for the Xe driver.

## Integration Points

Every assigned implementation file integrates through `struct xe_gt`: topology writes `fuse_topo`, GuC code reaches `gt->uc.guc`, ADS and capture use `hw_engines` and `default_lrc`, CT code navigates from GuC CT to GT, and MMIO paths use `gt->mmio`. Register steering fields are consumed by MCR helpers and capture list generation.

## Risks

Because this header is widely included, layout changes have broad compile and ABI-within-driver impact. Bitmap capacity constants must remain consistent with register arrays and platform maximums. The `_Generic` conversion helpers assume valid object embedding and initialized `tile` pointers. `struct xe_gt` combines many lifecycle domains, so initialization ordering matters: consumers must not use fields such as `uc`, `fuse_topo`, steering, or default LRCs before their respective init phases complete.

## Test/Build Signals

The strongest signal is successful full Xe driver compilation, since this header fans out to most subsystems. Runtime signals include GT initialization completing, GuC bring-up using `gt->uc`, topology dumps showing `fuse_topo`, and debug/PM/reset paths operating without uninitialized-field assertions.
