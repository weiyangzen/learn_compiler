# Research: sources/linux/drivers/platform/x86/intel/speed_select_if/isst_if_common.c

## Purpose
Provides the shared `/dev/isst_interface` character-device implementation, command validation, CPU/package topology lookup, command replay storage, and registration API for Speed Select mailbox/MMIO transports.

## Important APIs/Data Structures
`punit_callbacks[ISST_IF_DEV_MAX]` stores registered transport callbacks. `struct isst_cmd` records set commands for resume replay in a hash table. `isst_cpu_info` and `isst_pkg_info` cache CPU package, die, punit CPU id, and PCI bus data. Exported functions include `isst_if_cdev_register()`, `isst_if_cdev_unregister()`, `isst_if_get_pci_dev()`, `isst_if_mbox_cmd_invalid()`, `isst_if_mbox_cmd_set_req()`, `isst_store_cmd()`, and `isst_resume_common()`.

## Control Flow
Module init matches supported CPUs, initializes CPU topology with a CPU hotplug state, and registers a singleton misc device. Open enforces single-user access and tries module references for registered callbacks. IOCTL handling validates platform info, physical-id requests, MSR whitelist access, and multi-command mailbox/MMIO batches before dispatching registered callbacks. Set-type commands are stored unless executing resume replay. Exit unregisters the misc device, tears down CPU info, and clears stored commands.

## Dependencies
Uses misc char devices, ioctl user-copy helpers, x86 CPU match data, PCI lookup, CPU hotplug callbacks, MSR reads/writes, hash tables, module references, mutexes, and UAPI `isst_if.h`.

## Integration Points
Legacy transport modules register callbacks by device type. User-space SST tools use `/dev/isst_interface` to issue mailbox, MMIO, MSR, physical-id, and platform-info requests.

## Risks
The misc device is single-open, so concurrent tools are serialized by failure. Resume replay depends on correctly identifying set commands and saved parameters. PCI device lookup relies on cached bus data and reference management.

## Test/Build Signals
Runtime signals include misc device creation, ioctl return codes, CPU hotplug initialization, and replay behavior across suspend/resume. Build fails if UAPI command structures or callback prototypes drift.
