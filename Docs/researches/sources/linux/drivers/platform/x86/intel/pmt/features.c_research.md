# Research: sources/linux/drivers/platform/x86/intel/pmt/features.c

## Purpose
Provides the shared metadata tables for Intel PMT feature discovery: stable feature names, expected feature table layouts, and human-readable capability bit names.

## Important APIs/Data Structures
Exports `pmt_feature_names[]` in namespace `INTEL_PMT_DISCOVERY`. `feature_layout[]` maps each `enum pmt_feature_id` to `LAYOUT_WATCHER`, `LAYOUT_RMID`, `LAYOUT_COMMAND`, or `LAYOUT_CAPS_ONLY`. `struct pmt_cap` arrays describe common and feature-specific capability masks, with pointer arrays such as `pmt_caps_pcpt`, `pmt_caps_crashlog`, and `pmt_caps_rmid_energy`.

## Control Flow
This file has no runtime algorithm. Consumers index the metadata arrays after validating a feature id, then walk null-terminated `struct pmt_cap` arrays to render capability names or choose sysfs layouts.

## Dependencies
Depends on `linux/intel_pmt_features.h` for feature ids, layout enum, and capability mask definitions. Uses the kernel export API for namespace-scoped symbol visibility.

## Integration Points
`discovery.c` uses the name table for kobject names and diagnostics, layout table for sysfs group selection, and capability arrays for `caps_show()`. Any other PMT discovery consumer must keep its feature id handling consistent with these arrays.

## Risks
The arrays rely on designated initializers but still assume the public feature enum remains compatible. Adding a feature requires updating the name, layout, and capability tables together, otherwise sysfs rendering may fail or expose incomplete capabilities.

## Test/Build Signals
Build failures appear as missing capability constants or enum values after PMT header changes. Runtime validation is indirect: discovered PMT features should appear under their expected names and `caps` sysfs files should render meaningful capability labels.
