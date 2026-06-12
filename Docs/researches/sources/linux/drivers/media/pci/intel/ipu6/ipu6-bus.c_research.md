# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-bus.c

## Purpose
This file implements the internal IPU6 auxiliary bus wrapper. It creates child devices for IPU6 functional blocks, attaches a runtime-PM domain that powers blocks through buttress controls, and tracks child devices on the parent IPU6 device list.

## Important APIs/data structures
The main APIs are `ipu6_bus_initialize_device()`, `ipu6_bus_add_device()`, and `ipu6_bus_del_devices()`. The private `ipu6_bus_pm_domain` supplies runtime suspend/resume hooks. `ipu6_bus_release()` frees the child device and platform data. State lives in `struct ipu6_bus_device` from `ipu6-bus.h`.

## Control flow
Initialization allocates an `ipu6_bus_device`, fills parent IPU pointers, platform data, buttress control data, auxiliary name/id, and release callback, then calls `auxiliary_device_init()`, installs the PM domain, and enables runtime PM in a forbidden state. Adding a device calls `auxiliary_device_add()`, appends the child to `isp->devices` under a mutex, and allows runtime PM. Deletion disables runtime PM, removes each child from the list, deletes it from the auxiliary bus, and uninitializes it. Runtime resume powers on via `ipu6_buttress_power()` before generic resume; runtime suspend runs generic suspend before powering the block down.

## Dependencies
It depends on Linux auxiliary bus, device PM domains, PCI, runtime PM, list/mutex helpers, and IPU6 buttress power control. It includes `ipu6.h`, `ipu6-bus.h`, `ipu6-buttress.h`, and `ipu6-dma.h`.

## Integration points
This file connects the PCI-level `struct ipu6_device` to auxiliary child drivers such as ISYS and PSYS. Its PM domain is the bridge between auxiliary device runtime PM and shared buttress power registers.

## Risks
Runtime PM failure handling is delicate: a failed power-down triggers a generic resume attempt and returns busy/error. Child deletion must not race with users of `isp->devices`; the file uses a global mutex for list edits. `ipu6_bus_release()` owns `adev->pdata`, so callers must not free that platform data elsewhere.

## Test/build signals
Build signals come from successful linking with auxiliary bus and buttress symbols. Runtime signals include child auxiliary devices appearing, their drivers probing, runtime suspend/resume powering blocks through buttress, and clean removal without list or PM warnings.
