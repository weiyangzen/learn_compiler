# Research: sources/linux/drivers/platform/x86/intel/pmt/discovery.c

## Purpose
Implements the Intel Platform Monitoring Technology feature discovery auxiliary driver. It parses VSEC discovery resources, builds per-feature sysfs objects, and exports feature flags back to PMT telemetry entries.

## Important APIs/Data Structures
`struct feature_discovery_table` mirrors the hardware discovery entry. `struct feature_table` stores decoded header, caps, command/watcher/RMID fields, and GUIDs. `struct feature` wraps the decoded table with a kobject, feature id, sysfs group, and global list linkage. `intel_pmt_get_features()` is the exported integration API used by telemetry entries.

## Control Flow
Probe creates an `intel_pmt_class` device named `features-<parent>` and iterates `intel_vsec_device` resources. Each resource is mapped, decoded, filtered for duplicate/invalid/reserved entries, and then remapped as a feature table. The table layout selects the sysfs attribute group. Fully initialized features are added to a global list protected by `feature_list_lock`. Removal deletes list entries, removes sysfs groups, drops kobject references, and unregisters the feature device.

## Dependencies
Uses auxiliary bus, Intel VSEC helpers, PMT class helpers, MMIO resource mapping, kobjects/sysfs, bitfield helpers, list/mutex primitives, and public PMT feature metadata from `linux/intel_pmt_features.h`.

## Integration Points
Matches `intel_vsec.discovery`. Sysfs exposes capability names, GUIDs, RMID counts, watcher periods, and command/stream sizes. `intel_pmt_get_features()` matches feature GUIDs to telemetry entries from the same parent device and sets `entry->feature_flags` and `entry->num_rmids`.

## Risks
Feature id values are used in `BIT(id)` masks, so invalid ids must be rejected before masking. A failed probe relies on `priv->count` only tracking fully initialized features. Table-size validation prevents reading beyond mapped feature resources.

## Test/Build Signals
Build requires PMT/VSEC symbols and `INTEL_PMT` namespace imports. Runtime signals include sysfs feature directories under the PMT class device and probe messages for duplicate, unsupported BAR, unrecognized access type, or bad table size.
