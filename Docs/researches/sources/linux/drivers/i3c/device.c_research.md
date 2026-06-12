# Research: sources/linux/drivers/i3c/device.c

## Purpose
This file implements the exported client-driver-facing I3C device API: private transfers, static-to-dynamic address assignment, device information, IBI lifecycle, ID matching, and I3C driver registration.

## Important APIs/Data Structures
- `i3c_device_do_xfers()` validates transfer arrays, handles runtime PM, takes the normal-use bus lock, and calls `i3c_dev_do_xfers_locked()`.
- `i3c_device_do_setdasa()` runs SETDASA through the locked internal helper.
- `i3c_device_get_info()` snapshots `struct i3c_device_info`.
- `i3c_device_request_ibi()`, `enable_ibi()`, `disable_ibi()`, and `free_ibi()` wrap the internal IBI helpers with bus and per-device IBI locking.
- `i3c_device_match_id()` compares DCR, manufacturer, part, and extra PID fields against a driver ID table.
- `i3c_driver_register_with_owner()` and `i3c_driver_unregister()` register drivers on `i3c_bus_type`.

## Control Flow
Public operations first validate inputs, resume the bus if needed, take `i3c_bus_normaluse_lock()`, then call the corresponding locked helper from `master.c`. IBI APIs also lock `dev->desc->ibi_lock`. IBI enable intentionally keeps runtime PM active unless IBIs are allowed during runtime suspend; disable balances the runtime PM reference after disabling and waiting for pending IBIs. Driver registration sets owner and bus type, requires a probe callback, and delegates to the driver core.

## Dependencies
- Internal declarations from `internals.h`.
- I3C core types and `i3c_bus_type`, implemented in `master.c`.
- Runtime PM helpers exposed as I3C bus wrappers.
- Linux driver core and module export infrastructure.

## Integration Points
- This is the main API surface used by I3C client drivers.
- Bridges public `struct i3c_device` objects to internal `struct i3c_dev_desc` descriptors.
- Provides modalias-independent ID matching logic consumed by the bus match path in `master.c`.

## Risks
- Transfer validation rejects zero-length or missing data buffers before reaching controller drivers.
- `i3c_device_get_supported_xfer_mode()` assumes `dev->desc` and master information are valid.
- IBI runtime PM reference balancing is subtle because enabled IBIs may intentionally keep a controller resumed.
- `i3c_device_match_id()` cannot match part or extra-info fields when the PID has randomized lower bits.

## Test/Build Signals
- Build the I3C core and at least one client driver using exported symbols.
- Exercise SDR/HDR transfer rejection paths, SETDASA, ID matching with randomized and fixed PIDs, and IBI request/enable/disable/free sequencing.
- Lockdep and runtime PM testing are important for IBI paths.
