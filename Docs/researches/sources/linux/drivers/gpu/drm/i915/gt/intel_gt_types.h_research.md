# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_types.h

## Purpose
This header defines the core GT data model used across the listed files: GT identity, hardware topology, engines, PM state, reset state, MCR steering, sysfs/debug state, buffer pools, firmware, and per-GT runtime services.

## Important APIs/data structures
Key types include `struct intel_mmio_range`, `enum intel_steering_type`, `enum intel_submission_method`, `struct gt_defaults`, `enum intel_gt_type`, `struct intel_gt`, `struct intel_gt_definition`, and `enum intel_gt_scratch_field`. The `intel_gt` struct embeds uc/GSC/WOPCM, TLB state, workaround lists, timelines, request work, watchdog work, wakeref/user wakeref, reset, clock fields, LLC/RC6/RPS, IRQ state, stats, engine lookup arrays, CCS state, VM, buffer pool, scratch VMA, migrate state, MCR tables/lock, GT info, MOCS, sysfs kobjects, wedge work, perf state, and GGTT linkage.

## Control flow
There is no executable flow. The layout defines ownership and synchronization boundaries used by lifecycle, PM, MCR, IRQ, request, buffer pool, debugfs, and sysfs code.

## Dependencies
It includes Linux synchronization/work types and many i915 GT-related type headers, including uc, GSC, VMA, perf, engine, buffer pool, hwconfig, LLC, reset, RC6, RPS, migrate, wakeref, and WOPCM.

## Integration points
Every listed implementation file reads or writes portions of `struct intel_gt`. `struct intel_gt_definition` feeds extra GT probing. `steering_table` and steering enums connect to MCR. `gt_defaults` connects to PM sysfs defaults.

## Risks
This is a high-blast-radius header: field reordering or type changes can affect initialization order, locking, sysfs/debugfs lifetime, PM state, and engine lookup. Lock comments, especially for `mcr_lock`, encode ordering requirements.

## Test/build signals
Build coverage is broad because many files include this header. Runtime signals include successful multi-GT probe, PM transitions, IRQ routing, request retirement, sysfs/debugfs registration, and clean driver release.
