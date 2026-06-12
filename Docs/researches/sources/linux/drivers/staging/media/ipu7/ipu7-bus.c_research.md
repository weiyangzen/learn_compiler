# Research: sources/linux/drivers/staging/media/ipu7/ipu7-bus.c

## Purpose
Implements IPU7 auxiliary bus-device creation, registration, deletion, and runtime PM domain hooks for subsystem devices.

## Important APIs/Data Structures
The file owns `ipu7_bus_pm_domain`, a global device-list mutex, and release callback. Public APIs are `ipu7_bus_initialize_device()`, `ipu7_bus_add_device()`, and `ipu7_bus_del_devices()`.

## Control Flow
Initialization allocates `ipu7_bus_device`, stores parent IPU state/control/pdata, sets an auxiliary-device name/id/release callback, initializes the auxiliary device, attaches the PM domain, forbids runtime PM, and enables it. Adding the device calls `auxiliary_device_add()`, links it into `isp->devices`, and allows runtime PM. Deletion disables runtime PM, removes each device from the IPU list, deletes and uninitializes the auxiliary device. Runtime resume powers the buttress-controlled subsystem before generic resume; runtime suspend does generic suspend first, then buttress powerdown, attempting generic resume if powerdown fails.

## Dependencies
Uses Linux auxiliary bus, runtime PM, PM domains, PCI IDs, list/mutex helpers, IPU7 core state, boot definitions, and DMA/buttress APIs.

## Integration Points
Subdevice drivers bind through the auxiliary bus. Runtime PM calls into `ipu_buttress_powerup()` and `ipu_buttress_powerdown()` using the per-device control descriptor.

## Risks
PM error recovery is subtle: suspend returns `-EBUSY` if powerdown fails but generic resume succeeds, and `-EIO` if both fail. The release callback frees `pdata`, so ownership must be transferred only once.

## Test/Build Signals
Build validates auxiliary bus and PM-domain APIs. Runtime signals include auxiliary devices appearing, PM transitions powering ISYS/PSYS, and clean removal without list corruption or use-after-free.
