# Research: sources/linux/drivers/platform/x86/lenovo/wmi-capdata.h

## Purpose
This header defines the Lenovo capability-data ABI shared between the capdata cache driver and its consumers, mainly `lenovo-wmi-other`.

## Important APIs/Data Structures
It defines support bits `LWMI_SUPP_VALID`, `LWMI_SUPP_GET`, and `LWMI_SUPP_SET`; attribute ID masks; device/type IDs; and `lwmi_attr_id()`. Data records are `struct capdata00`, `struct capdata01`, and `struct capdata_fan`. `struct lwmi_cd_binder` carries component binding outputs and the optional fan-list callback.

## Control Flow
The header has no runtime control flow. Its inline `lwmi_attr_id()` encodes device, feature, thermal-mode, and type fields into a 32-bit attribute ID using `FIELD_PREP()`.

## Dependencies
It depends on Linux bitfield and type helpers and forward declarations for `device`, `component_match`, and opaque `cd_list`.

## Integration Points
`wmi-capdata.c` implements the declared lookup and match helpers. `wmi-other.c` uses the support flags, record layouts, attribute IDs, and binder callback to expose firmware attributes and HWMON fan controls.

## Risks
The `cd_list` type is intentionally opaque, so consumers must use the exported lookup helpers. Attribute IDs must match firmware encoding exactly; a wrong field value silently causes unsupported lookups.

## Test/Build Signals
Build signals are successful inclusion by Lenovo WMI drivers and namespace-resolved exported symbols. Functional tests should confirm encoded IDs match records returned by Capability Data WMI blocks.
