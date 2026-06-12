# Research: sources/linux/drivers/hwmon/k10temp.c

## Purpose
`k10temp.c` monitors AMD Family 10h and newer CPU temperatures through PCI configuration space or AMD SMN registers. It exposes Tctl, optional Tdie, and Zen CCD temperatures plus selected thermal limit attributes.

## Important APIs and Data Structures
- Module parameter `force` allows loading despite AMD erratum 319 warnings.
- `struct k10temp_data` stores the PCI device, register reader callbacks, Tctl offset, raw-temperature adjustment mask, visible-channel bitmap, Zen CCD offset, and negative-temperature display flag.
- `tctl_offset_table[]` maps selected Ryzen/Threadripper models to known Tctl offsets used to expose Tdie.
- Register-reader callbacks include PCI config readers, Family 15h indexed northbridge readers, and Zen SMN readers.
- `k10temp_info` defines up to 14 temperature channels: Tctl, Tdie, and Tccd1 through Tccd12.
- `k10temp_hwmon_ops` implements `.read`, `.read_string`, and `.is_visible`.

## Control Flow
Probe first checks erratum 319 and refuses unreliable Family 10h socket combinations unless `force=1`. It allocates state, always enables Tctl, sets negative-temperature display for AMD Industrial 3255, and chooses the temperature-reader path based on CPU family/model and Zen feature state. Zen systems read current Tctl/Tdie from SMN base registers and optionally scan CCD temperature registers; pre-Zen systems use PCI config or indexed northbridge registers.

`k10temp_get_ccd_support()` probes model-dependent CCD offsets and marks channels visible only when the valid bit is set and the read succeeds. `get_raw_temp()` converts the reported temperature field to millidegrees and applies the 49 C adjustment when range or TJ select bits indicate it. `k10temp_read_temp()` handles Tctl, Tdie, CCD temperatures, a fixed non-Zen max value, and HTC-derived critical/hysteresis values. Visibility hides unavailable channels, Zen-inapplicable max/crit fields, and labels on non-Zen systems.

## Dependencies
- PCI driver core and AMD/Hygon PCI device IDs.
- `boot_cpu_data`, CPUID helpers, and `cpu_feature_enabled(X86_FEATURE_ZEN)`.
- AMD northbridge helpers from `asm/amd/node.h`, especially `amd_smn_read()`.
- hwmon `with_info` registration.

## Integration Points
- PCI driver `k10temp` binds to AMD/Hygon northbridge/data-fabric function 3 device IDs across Family 10h through 1Ah.
- Sysfs labels are exposed only on Zen CPUs so users can distinguish Tctl, Tdie, and CCD channels.
- Thermal critical attributes depend on NB capabilities and HTC enablement.
- The driver relies on global boot CPU identity rather than per-device model data, matching the CPU package nature of the sensor.

## Risks
- Zen CCD register addresses and formulas are partly empirical, as noted in the source comments.
- Family/model tables must be updated for new CPU generations or CCD offsets/channels may be missing.
- Erratum 319 handling prevents known unreliable sensors unless overridden, but `force` can expose bad data.
- Negative temperatures are normally clamped to zero except for a specific AMD Industrial model.
- SMN read failures can silently remove CCD channels during probe or return errors during reads.

## Test and Build Signals
- Build requires PCI, hwmon, x86 AMD CPU helpers, and AMD node/SMN support.
- Runtime validation should cover representative pre-Zen, Family 15h, Zen, Zen2/3/5, APU, Threadripper, Hygon, and erratum-affected systems.
- Sysfs checks should confirm visible labels/channels match `show_temp`, Tdie offsets are applied for table entries, CCD validity gating works, and HTC critical fields appear only when supported/enabled.
