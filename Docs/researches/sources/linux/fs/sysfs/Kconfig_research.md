# Research: sources/linux/fs/sysfs/Kconfig

## Purpose
This Kconfig file defines `CONFIG_SYSFS`, the build-time switch for sysfs support. Sysfs is the virtual filesystem used to expose kernel objects, attributes, and object relationships to user space.

## Important APIs/data structures
The only symbol is `SYSFS`, a boolean option shown only under `EXPERT`, defaulting to `y`, and selecting `KERNFS`. Its help text documents sysfs as a dependency for device discovery, driver binding information, subsystem tuning, hotplug policy, and some boot-device workflows.

## Control flow
Kconfig evaluation selects `KERNFS` whenever `SYSFS` is enabled. The resulting `CONFIG_SYSFS` controls compilation of the sysfs object files through the surrounding build system and controls availability of sysfs APIs and mount support.

## Dependencies
The direct dependency is `KERNFS`, which supplies the generic tree, file, namespace, and mount machinery that sysfs wraps. The help text also describes practical dependencies from user-space agents and kernel subsystems that expect sysfs.

## Integration points
`CONFIG_SYSFS` enables the code in `fs/sysfs/` and the public sysfs APIs used by kobjects, driver core, device model, block subsystem, and tracefs mount-point creation. Disabling it affects boot and user-space device management expectations.

## Risks
Although the option exists for small embedded systems, disabling sysfs can break common user-space assumptions and may require specifying the root device by major/minor numbers. Since `SYSFS` selects `KERNFS`, changes here influence broader kernfs build coverage.

## Test/build signals
Build signals are `CONFIG_SYSFS=y` including `file.o`, `dir.o`, `symlink.o`, `mount.o`, and `group.o`; `CONFIG_SYSFS=n` must compile dependent code conditionally. Runtime signals are successful sysfs registration and mount, normally visible as `/sys`.
