# Research: sources/linux/drivers/hwmon/k8temp.c

## Purpose
`k8temp.c` monitors AMD K8 core temperatures through PCI configuration register `0xe4`. It supports up to four temperature inputs representing sensor-place and core-select combinations.

## Important APIs and Data Structures
- `struct k8temp_data` stores `update_lock`, detected sensor presence bits, inverted core-select state, and a temperature offset.
- Macros define raw conversion and selector bits: `TEMP_FROM_REG()`, `REG_TEMP`, `SEL_PLACE`, and `SEL_CORE`.
- `is_rev_g_desktop()` identifies RevG desktop CPUs that need a 21 C offset.
- `k8temp_ops` implements hwmon `.is_visible` and `.read` using `k8temp_info` with four temp input channels.

## Control Flow
Probe rejects old K8 revisions lacking the thermal feature, detects models where the core-select bit is inverted, warns about erratum 141 for newer models, applies a RevG desktop temperature offset, and tests whether selector bits can be changed. It then probes secondary sensor/core availability by selecting combinations and rejecting channels that read an implausible raw zero value. After initializing the mutex, it registers a hwmon device.

Reads derive core and sensor-place from the hwmon channel index, optionally invert the core selector, lock the update mutex, rewrite selector bits in `REG_TEMP`, read the dword temperature register, unlock, and convert the raw byte to millidegree Celsius with any model offset. Visibility hides channel combinations whose selector bits were not detected.

## Dependencies
- PCI driver core and AMD K8 northbridge miscellaneous device ID.
- x86 `boot_cpu_data` and CPUID brand-index logic.
- hwmon `with_info` API and mutex protection around selector writes.

## Integration Points
- PCI driver `k8temp` binds to `PCI_DEVICE_ID_AMD_K8_NB_MISC`.
- Exposes four `temp*_input` channels through hwmon, with visibility based on runtime detection.
- The driver manipulates shared selector bits in a PCI config register, so reads are serialized with `update_lock`.

## Risks
- Sensor-channel detection relies on raw zero being unlikely because it represents -49 C.
- Some RevF/RevG systems may report wrong readings due to documented errata; the driver only warns for inverted select cases.
- Global CPU model information is used for all matched PCI devices.
- There are no writable attributes, but read operations temporarily reprogram selector bits.

## Test and Build Signals
- Build requires PCI, hwmon, x86 processor helpers, and mutex support.
- Runtime tests should check supported and rejected revisions, RevG offset behavior, visibility of only detected channels, and stable readings under concurrent sysfs reads.
