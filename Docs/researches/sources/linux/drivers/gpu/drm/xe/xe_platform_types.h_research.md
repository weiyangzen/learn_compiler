# Research: sources/linux/drivers/gpu/drm/xe/xe_platform_types.h

## Purpose
`xe_platform_types.h` defines the platform and subplatform enums used throughout Xe device identification and feature gating.

## Important APIs/Data Structures
- `enum xe_platform` lists supported platform families from Tiger Lake through Nova Lake variants and Crescent Island.
- `enum xe_subplatform` lists more specific variants such as RPLU, RPLS, DG2 G10/G11/G12, and Battlemage G21.

## Control Flow
There is no runtime control flow. The enums are assigned stable integral values by declaration order, with uninitialized and none sentinels.

## Dependencies
The header has no includes. It is intentionally small so descriptors and feature code can use platform IDs without pulling in device internals.

## Integration Points
- `xe_pci_types.h` embeds these enums in PCI descriptors.
- `xe_pci.c` populates `xe->info.platform` and `xe->info.subplatform`.
- Feature code uses platform/subplatform checks for workarounds, PAT tables, PM policy, display behavior, and hardware capabilities.

## Risks
- The comment requires graphics-version and chronological ordering; careless insertion can make platform comparisons or expectations misleading.
- Any new enum needs PCI descriptor, string/logging, and feature-gating updates elsewhere.
- `XE_SUBPLATFORM_NONE` and `UNINITIALIZED` are distinct and should not be conflated.

## Test/Build Signals
- Compile coverage catches missing enum users.
- Probe logs and platform-specific feature behavior validate correct enum assignment.
