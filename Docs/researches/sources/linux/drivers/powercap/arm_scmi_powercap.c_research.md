# Research: sources/linux/drivers/powercap/arm_scmi_powercap.c

## Purpose
This driver exposes SCMI Powercap protocol domains through the generic powercap framework, allowing userspace to monitor and configure firmware-managed power caps.

## Important APIs and Data Structures
- `struct scmi_powercap_zone` wraps an SCMI domain, its protocol handle/info, tree metadata, registration state, and `powercap_zone`.
- `struct scmi_powercap_root` tracks all domains, registered zones grouped by height, and the pending SCMI zone list.
- `zone_ops` implements power measurement and zone enable/disable.
- `constraint_ops` implements power cap and PAI time-window get/set plus min/max metadata.
- `powercap_ops` is the SCMI protocol operation table acquired from firmware.

## Control Flow
Module init registers a powercap control type named `arm-scmi` and registers the SCMI driver. Probe obtains the SCMI Powercap protocol, queries domain count and info, marks abstract-scale domains invalid, then registers zones with parent-before-child ordering. Registration walks parent chains, stores successful zones by tree height, and unregisters children before parents on failure or remove. Property callbacks normalize requested cap/time values to firmware-supported ranges and steps before calling SCMI protocol setters.

## Dependencies
The driver depends on the SCMI core and Powercap protocol, the powercap sysfs framework, list handling, managed allocation, and firmware-provided domain metadata with validated parent IDs.

## Integration Points
It binds via SCMI device ID `{ SCMI_PROTOCOL_POWERCAP, "powercap" }`. Userspace sees domains under the `arm-scmi` powercap control type. It integrates with firmware for measurements, cap enable, cap value, and PAI window operations.

## Risks
Domains using an abstract power scale are skipped only if they are leaves; invalid internal nodes abort registration. `scmi_top_pcntrl` and `powercap_ops` are global, so the design assumes a single control-type context. Normalization rounds down after clamping, which may produce lower-than-requested caps. Unregister uses `list_for_each_entry()` while unregistering zones; list mutation by release callbacks would need care.

## Test and Build Signals
Build requires `CONFIG_ARM_SCMI_PROTOCOL`, powercap, and SCMI protocol headers. Runtime tests should cover firmware with flat and nested domains, mW and uW scaling, cap/time normalization, abstract-scale leaves/internal nodes, enable toggling, measurements unsupported by a domain, and remove-time child-before-parent unregister.
