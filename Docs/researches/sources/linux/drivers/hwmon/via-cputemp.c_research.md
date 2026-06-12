# Research: sources/linux/drivers/hwmon/via-cputemp.c

## Purpose
This file implements per-CPU hwmon temperature reporting for VIA/Centaur C7 and Nano processors. It creates a platform device for each online supported CPU, reads temperature from model-specific MSRs, and optionally exposes CPU VID through the hwmon VID helper.

## Important APIs/Data Structures
`struct via_cputemp_data` stores the hwmon device, name, VRM, CPU id, temperature MSR, and optional VID MSR. Sysfs attributes include `name`, `temp1_label`, `temp1_input`, and optional `cpu0_vid`. `struct pdev_entry` tracks hotplug-created platform devices in `pdev_list` protected by `pdev_list_mutex`.

`temp_show()` calls `rdmsr_safe_on_cpu()` on the target CPU and reports the low 24 bits of EAX in millidegrees. `cpu0_vid_show()` reads the VID MSR and converts `~edx & 0x7f` with `vid_from_reg()`.

## Control Flow
`via_cputemp_init()` first checks CPU support with `x86_match_cpu()`, registers the platform driver, and installs a dynamic CPU hotplug state. When a CPU comes online, `via_cputemp_online()` allocates a platform device named `via_cputemp` with the CPU number as the id, adds it, and records it in the list. On down-prepare, the matching platform device is unregistered and removed from the list.

`via_cputemp_probe()` picks the correct MSR based on family/model, verifies the temperature MSR is readable, creates the sysfs group, determines VRM when VID is supported, adds the optional VID file, and registers hwmon. Removal unregisters hwmon and removes attributes.

## Dependencies
The driver depends on x86 CPU matching, CPU hotplug, platform devices, MSR accessors, hwmon/hwmon-sysfs, hwmon VID helpers, mutex/list infrastructure, and VIA/Centaur CPU model definitions.

## Integration Points
Integration points are the x86 CPU ID table, CPU hotplug callbacks, `platform_driver_register()`, manual sysfs groups, and `hwmon_device_register()`. The driver is not discovered through firmware; CPU model matching creates the platform devices.

## Risks
MSR read failures return `-EAGAIN` from sysfs reads, so hotplug/offline races or firmware restrictions can surface to userspace. The source currently uses `kzalloc_obj(struct pdev_entry)`, which is not a standard allocation form in ordinary kernel C and should be reviewed as a build risk in this tree. Temperature scaling assumes the selected VIA MSR encoding returns millidegrees after multiplying the low 24 bits by 1000. VID is optional and only available for selected C7 models.

## Test/Build Signals
Build signals are `MODULE_DEVICE_TABLE(x86cpu, cputemp_ids)`, `module_init(via_cputemp_init)`, `module_exit(via_cputemp_exit)`, and the CPU hotplug state setup. Tests should compile the allocation path, validate model-to-MSR selection, simulate CPU online/offline device lifecycle, and exercise sysfs behavior when `rdmsr_safe_on_cpu()` fails.
