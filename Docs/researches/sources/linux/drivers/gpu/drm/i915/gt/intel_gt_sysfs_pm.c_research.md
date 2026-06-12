# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_sysfs_pm.c

## Purpose
This file creates GT PM sysfs attributes for RC6 residency, RPS frequencies and thresholds, GuC SLPC controls, throttle reasons, media frequency factors, media fused frequencies, and default RPS values.

## Important APIs/data structures
The public entry is `intel_gt_sysfs_pm_init`. It defines macro-generated show/store functions for per-GT and legacy device attributes, RC6 attribute groups, RPS frequency attributes, SLPC attributes, throttle boolean attributes, media performance attributes, and `.defaults` attributes backed by `gt->defaults`.

## Control flow
Attribute helpers detect whether the callback came from a per-GT kobject or the parent device. Legacy reads aggregate all GTs, using minimum for RC6 residency and maximum for frequencies; legacy writes apply to each GT until a failure. Initialization adds RC6 groups when PM/RC6 exist, RPS files for Gen6+, threshold files only for per-GT non-SLPC RPS, punit request frequency, SLPC files when GuC SLPC is used, throttle reason files when the perf-limit register is valid, media ratio files when supported, and default files under `.defaults`.

## Dependencies
It depends on `intel_gt.h`, `intel_gt_print.h`, `intel_gt_regs.h`, `intel_gt_sysfs.h`, `intel_gt_sysfs_pm.h`, pcode, RC6, RPS, and i915 sysfs/device helpers.

## Integration points
`intel_gt_sysfs.c` calls this for both the legacy parent object and each per-GT object. The file bridges user sysfs controls to RPS, RC6, GuC SLPC, pcode, and uncore register reads.

## Risks
Macro-generated handlers must pair the right attribute names with the right private-data lookup. Legacy multi-GT writes can partially apply if a later GT fails. Media frequency factor accepts only encodable fixed/dynamic modes. Hardware reads require runtime PM where used.

## Test/build signals
Build coverage validates many generated symbols. Runtime signals include correct sysfs file presence by platform, valid min/max aggregation, successful RPS/SLPC writes, and warning-free group creation.
