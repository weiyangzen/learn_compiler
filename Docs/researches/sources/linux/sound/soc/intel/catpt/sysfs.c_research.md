# Research: sources/linux/sound/soc/intel/catpt/sysfs.c

## Purpose
`sysfs.c` exposes CATPT firmware information through device sysfs attributes. It provides read-only `fw_version` and `fw_info` attributes grouped into `catpt_attr_groups` for the platform driver.

## Important APIs/Data Structures
The key functions are `fw_version_show()` and `fw_info_show()`. `fw_version_show()` uses `struct catpt_fw_version` and `catpt_ipc_get_fw_version()` to format `type.major.minor.build`. `fw_info_show()` prints the firmware info string stored in `cdev->ipc.config.fw_info`.

## Control Flow
Reading `fw_version` resumes the device with `pm_runtime_resume_and_get()`, sends an IPC query, schedules autosuspend with `pm_runtime_put_autosuspend()`, converts firmware status with `CATPT_IPC_RET()`, and emits the version. Reading `fw_info` does not force runtime resume and simply reports cached firmware-ready data.

## Dependencies
It depends on Linux runtime PM, sysfs attribute helpers through the device model, and local `core.h`/message definitions.

## Integration Points
`device.c` attaches `catpt_attr_groups` as `dev_groups` in the CATPT platform driver. `ipc.c` populates `cdev->ipc.config` after firmware-ready notification, which backs `fw_info`.

## Risks
`fw_info` assumes firmware-ready IPC config has been populated before users read the file. `fw_version` can fail if runtime resume or IPC fails; callers see a negative errno. The cached string length is bounded by `FW_INFO_SIZE_MAX` in `messages.h`.

## Test/Build Signals
Build signals include exported `catpt_attr_groups` resolving against `core.h`. Runtime signals include readable sysfs attributes, successful PM resume/autosuspend pairing, and correct version formatting from firmware IPC.
