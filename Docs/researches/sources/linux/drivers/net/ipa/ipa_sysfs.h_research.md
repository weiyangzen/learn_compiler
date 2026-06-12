# Research: sources/linux/drivers/net/ipa/ipa_sysfs.h

## Purpose
`ipa_sysfs.h` declares the sysfs attribute groups exposed by the IPA platform driver.

## Important APIs/Data Structures
The header exports four `const struct attribute_group` objects: `ipa_attribute_group`, `ipa_feature_attribute_group`, `ipa_endpoint_id_attribute_group`, and `ipa_modem_attribute_group`.

## Control Flow
There is no executable flow in the header. `ipa_main.c` collects these groups into the platform driver's `dev_groups` list so the driver core creates attributes for bound devices.

## Dependencies
The header relies on `struct attribute_group` being declared by including code. The implementation includes Linux sysfs/device headers and IPA internals.

## Integration Points
This is the narrow contract between `ipa_sysfs.c` and the platform driver declaration in `ipa_main.c`. The groups expose version, feature, and endpoint ID information derived from `struct ipa`.

## Risks
Consumers must include appropriate Linux sysfs declarations before or alongside this header. The symbols are data exports, so missing definitions cause link failures rather than compile errors in this header.

## Test/Build Signals
Build/link success confirms all groups are defined. Runtime signal is successful device binding with sysfs files created.
