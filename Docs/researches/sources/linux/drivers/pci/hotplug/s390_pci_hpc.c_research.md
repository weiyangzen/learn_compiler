# Research: sources/linux/drivers/pci/hotplug/s390_pci_hpc.c

## Purpose
This file implements the PCI hotplug slot operations for IBM Z zPCI functions. It exposes zPCI configure, deconfigure, reset, and status operations through the generic PCI hotplug core.

## Important APIs and Data Structures
The public functions are `zpci_init_slot(struct zpci_dev *zdev)` and `zpci_exit_slot(struct zpci_dev *zdev)`. The operation table `s390_hotplug_slot_ops` implements enable, disable, reset, power status, and adapter status. Operations convert from `struct hotplug_slot` to `struct zpci_dev`.

## Control Flow
Enable locks `zdev->state_lock`, requires standby state, calls `sclp_pci_configure()`, marks the device configured, and scans it into Linux PCI. Disable locks the same state, requires configured state, rejects devices with enabled VFs, and calls `zpci_deconfigure_device()`. Reset uses `mutex_trylock()` to avoid blocking during state transitions, only resets configured functions, and supports probe mode. Slot init assigns the ops and registers a slot named from the function ID.

## Dependencies
The file depends on s390 zPCI internals, SCLP PCI configure services, PCI hotplug core, `pci_num_vf()` from SR-IOV support, and zPCI debug helpers.

## Integration Points
The zPCI bus/device setup code calls `zpci_init_slot()` when exposing a function as a hotplug slot and `zpci_exit_slot()` during teardown. Generic hotplug sysfs operations then enter this file.

## Risks
State transitions must be serialized by `state_lock`. Disable refuses PFs with active VFs, avoiding removal while SR-IOV is enabled. Reset uses trylock and returns `-EIO` if a transition is active, which callers must treat as a transient or unsupported state.

## Test and Build Signals
Build coverage requires s390 PCI hotplug support. Runtime signals include hotplug slot registration with an eight-digit FID name, successful configure/deconfigure via sysfs, refusal to disable when VFs exist, and reset success only in configured state.
