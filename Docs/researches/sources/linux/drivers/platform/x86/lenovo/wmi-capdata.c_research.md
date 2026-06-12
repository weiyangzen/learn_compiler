# Research: sources/linux/drivers/platform/x86/lenovo/wmi-capdata.c

## Purpose
This driver caches Lenovo Capability Data WMI data blocks and exposes them to dependent Lenovo WMI drivers through the component framework. It handles Capability Data 00, Capability Data 01, and Fan Test Data, which describe support/default/range metadata for Lenovo Other Mode and fan features.

## Important APIs/Data Structures
`enum lwmi_cd_type` identifies the three data block kinds. `struct lwmi_cd_priv` stores the WMI device, cached `cd_list`, ACPI notifier, and sub-master state. `struct cd_list` is a tagged flexible-array cache for `capdata00`, `capdata01`, or `capdata_fan`. Exported APIs are `lwmi_cd_match_add_all()`, `lwmi_cd00_get_data()`, `lwmi_cd01_get_data()`, and `lwmi_cd_fan_get_data()` in namespace `LENOVO_WMI_CAPDATA`.

## Control Flow
Probe receives a type from the WMI ID table, allocates a typed `cd_list`, caches WMI block data, and registers either a normal component or a fan sub-component. Capability Data 00 may become a sub-master for Fan Test Data if the fan-test capability is valid. Capability Data 01 registers an ACPI notifier and refreshes its cache on AC adapter status notifications. On binding, capdata00/capdata01 pass list pointers to `lenovo-wmi-other`; capdata00 may also call a master callback once the fan sub-component state is known.

## Dependencies
The file uses ACPI WMI block queries, component binding, ACPI notifier registration, mutexes, flexible arrays, and exported Lenovo helper definitions from `wmi-capdata.h` and `wmi-helpers.h`.

## Integration Points
`lenovo-wmi-other` calls `lwmi_cd_match_add_all()` and receives capdata list pointers through `struct lwmi_cd_binder`. Fan Test Data is not exposed directly to the final master; it is delivered through capdata00's sub-master callback. The module exports symbols in `LENOVO_WMI_CAPDATA`.

## Risks
The component/sub-component ordering is subtle: reprobe and unbind paths must avoid duplicate fan callbacks or stale pointers. Capability data copies depend on firmware buffer size and instance count. Fan Test Data has custom packed parsing and truncates counts above `U8_MAX`; malformed or dummy ACPI blocks degrade to zero fan data instead of failing probe.

## Test/Build Signals
Build signals include component framework availability, namespace imports by consumers, and struct-size flexible-array allocation. Runtime signals are successful WMI matches for all three GUIDs, debug logs reporting registered item counts, successful component binding to `lenovo-wmi-other`, AC notifier recache on `ACPI_AC_NOTIFY_STATUS`, and valid `lwmi_cd*_get_data()` lookups.
