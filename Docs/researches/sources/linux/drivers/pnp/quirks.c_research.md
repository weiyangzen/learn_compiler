# Research: sources/linux/drivers/pnp/quirks.c

## Purpose
This file applies device-specific PNP resource fixups for hardware or firmware that reports incomplete, overly narrow, or conflicting resources.

## Important APIs/data structures
- Quirk functions adjust option lists or current resources for known IDs such as Creative AWE32/SB16, CMI8330, AD1815/ADS/AZT MPU devices, and system-resource devices `PNP0c01`/`PNP0c02`.
- `pnp_clone_dependent_set()` duplicates a dependent option set for variants with optional IRQs.
- Optional PCI/AMD-specific quirks inspect PCI BARs, AMD MMCONFIG ranges, and Intel MCHBAR space.
- `pnp_fixups[]` maps PNP ID patterns to quirk functions.
- `pnp_fixup_device()` runs matching quirks for a device.

## Control flow
The PNP core calls `pnp_fixup_device()` before registering a device. The function scans `pnp_fixups[]`, uses `compare_pnp_id()` for exact or wildcard matches, and invokes every matching quirk. Quirks mutate option/resource lists in place, add cloned options, disable partially overlapping system resources, or extend firmware-reported ranges.

## Dependencies
The file depends on PNP option/resource internals, PCI helpers when `CONFIG_PCI` is enabled, AMD northbridge helpers when `CONFIG_AMD_NB` is enabled, and I/O/resource overlap helpers.

## Integration points
Fixups run before devices are exposed to drivers and before resource assignment, so their changes affect sysfs options, auto-configuration, and system resource claiming. The system-resource quirks protect PCI drivers from PNP motherboard resources that partially overlap PCI BARs or chipset MMCONFIG/MCH ranges.

## Risks
Quirks are intentionally device-specific and can make resources less strict or disable them; incorrect ID matching can affect unrelated devices. List mutation while iterating option lists must preserve ordering and dependent-set semantics. PCI resource quirks depend on correct overlap logic to avoid disabling legitimate bridge windows.

## Test/build signals
Runtime signals are informational/warning logs when quirks adjust resources. Tests should confirm affected IDs receive extra/modified options and that `PNP0c01`/`PNP0c02` resources do not block PCI BAR ownership. Builds should cover variants with and without `CONFIG_PCI` and `CONFIG_AMD_NB`.
