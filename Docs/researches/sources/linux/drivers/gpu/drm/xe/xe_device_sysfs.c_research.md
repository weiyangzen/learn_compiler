# Research: sources/linux/drivers/gpu/drm/xe/xe_device_sysfs.c

## Purpose
`xe_device_sysfs.c` registers per-PCI-device sysfs attributes for Xe device knobs and status values. It covers D3cold VRAM threshold control, late-binding firmware version visibility, and Battlemage PCIe Gen5 auto-link-downgrade capability/status reporting.

## Important APIs/data structures
The exported API is `xe_device_sysfs_init(struct xe_device *xe)`. Attributes are declared with `DEVICE_ATTR_RW(vram_d3cold_threshold)` and admin-readable attributes for `lb_fan_control_version`, `lb_voltage_regulator_version`, `auto_link_downgrade_capable`, and `auto_link_downgrade_status`. Attribute groups are registered with `devm_device_add_group()`.

## Control flow
The D3cold show/store path converts the PCI device to `xe_device`, reads or updates `xe->d3cold.vram_threshold`, and uses `xe_pm_set_vram_threshold()` under runtime PM. Late-bind version show callbacks read PCODE capability and version mailboxes, decode major/minor/hotfix/build fields only when the relevant feature is provisioned, and print a dotted version. `late_bind_attr_is_visible()` hides unsupported attributes by querying PCODE capability. Auto-link callbacks read MMIO or PCODE status and emit booleans. `xe_device_sysfs_init()` conditionally adds D3cold attributes when `xe->d3cold.capable` and Battlemage-specific groups when not a VF.

## Dependencies
The file uses Linux device/kobject/sysfs APIs, PCI helpers, `xe_device.h`, `xe_mmio.h`, PCODE mailbox definitions, and runtime PM guards.

## Integration points
Probe-time device setup calls `xe_device_sysfs_init()`. Runtime PM and PCODE integration are required because attributes can be read after the device has runtime-suspended. Firmware update tooling can consume the PCIe downgrade attributes.

## Risks
PCODE failures suppress late-bind visibility or propagate read errors. Missing runtime PM protection would make MMIO/PCODE access unsafe. The Battlemage-only condition keeps attributes off VFs and other platforms; extending support must revisit visibility and register definitions.

## Test/build signals
Build signals are sysfs attribute compilation and availability of referenced PCODE/MMIO macros. Runtime signals are created files under the PCI device sysfs directory, successful reads/writes, and negative errors from malformed threshold input or failed mailbox reads.
