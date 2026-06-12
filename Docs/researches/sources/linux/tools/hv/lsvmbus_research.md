# Research: sources/linux/tools/hv/lsvmbus

## Purpose

`lsvmbus` is a Python utility that lists Hyper-V VMBus devices from sysfs with optional verbose metadata.

## Important APIs and Data Structures

- `vmbus_sys_path = /sys/bus/vmbus/devices` is the discovery root.
- `vmbus_dev_dict` maps known VMBus class IDs to readable device descriptions.
- `get_vmbus_dev_attr()` reads per-device sysfs attributes such as `id`, `class_id`, `device_id`, and `channel_vp_mapping`.
- `VMBus_Dev` instances store sysfs path, IDs, description, and formatted channel/CPU mappings.

## Control Flow

The script parses `-v/--verbose` count, verifies the VMBus sysfs root, iterates devices, reads attributes, sorts channel mappings by relid, stores device objects, sorts them by VMBus ID, and prints one of three formats based on verbosity.

## Dependencies

It depends on Python 3, `optparse`, and the Hyper-V VMBus sysfs hierarchy.

## Integration Points

It is installed by `tools/hv/Makefile` into the system sbin directory and helps users identify VMBus devices, class IDs, device IDs, sysfs paths, and channel target CPUs.

## Risks

The script assumes key sysfs attributes exist and indexes the first line of each read; missing files can raise exceptions despite `get_vmbus_dev_attr()` returning an empty list. The class ID table must be kept current for new device types.

## Test and Build Signals

There is no compile step. Runtime success prints `VMBUS ID ...` lines; `-v` adds class IDs and channel mappings, while higher verbosity also includes device IDs and sysfs paths.
