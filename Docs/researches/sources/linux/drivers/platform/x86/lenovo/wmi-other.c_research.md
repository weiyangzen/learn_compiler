# Research: sources/linux/drivers/platform/x86/lenovo/wmi-other.c

## Purpose
This driver exposes Lenovo Other Mode WMI controls through firmware attributes and HWMON fan channels. It uses Capability Data 00/01/Fan records to decide which CPU power and fan tuning attributes are safe to expose.

## Important APIs/Data Structures
`struct lwmi_om_priv` stores component-bound capdata lists, firmware-attributes objects, HWMON device, fan metadata, WMI device, and IDA allocation. `struct lwmi_fan_info` tracks support flags, last target, and min/max RPM. `struct tunable_attr_01` describes capdata01-backed tunable attributes such as `ppt_pl1_spl`, `ppt_pl2_sppt`, and `ppt_pl3_fppt`.

## Control Flow
Probe registers this WMI device as a component master and requests all capdata components. Master bind initializes fan state, binds capdata00/capdata01, collects fan support, registers HWMON after fan constraints are known, and creates firmware attribute groups for supported capdata01 tunables. HWMON read/write routes fan RPM get/set through Other Mode WMI methods. Firmware attribute current-value writes require GameZone custom mode and range-check against capdata01.

## Dependencies
The driver depends on WMI, HWMON, component framework, firmware attributes class, IDA, ksets/sysfs groups, Lenovo capdata exports, and Lenovo helper notifiers/method wrappers.

## Integration Points
It binds to the Other Mode GUID `DC2A8805-3A8C-41BA-A6F7-092E0089CD3B`. It imports `LENOVO_WMI_CAPDATA` and `LENOVO_WMI_HELPERS`. GameZone provides current thermal mode; capdata drivers provide capability metadata; HWMON exposes `lenovo_wmi_other`; firmware attributes expose devices named `lenovo-wmi-other-<id>`.

## Risks
The driver relies on component lifetime guarantees for opaque capdata pointers. Fan exposure has safety gates around support flags and min/max RPM; module parameters `expose_all_fans` and `relax_fan_constraint` intentionally weaken those gates. Firmware attribute support probing depends on both capdata and live WMI `GET` behavior, so unsupported or zero-returning firmware hides attributes.

## Test/Build Signals
Build signals include component, HWMON, firmware attributes, and namespace imports. Runtime tests should verify component bind/unbind, HWMON visibility under normal and module-parameter modes, fan target rounding/divisor behavior, custom-mode enforcement for CPU power attributes, and cleanup of sysfs groups and IDA IDs.
