# Research: sources/linux/drivers/fpga/dfl-fme-main.c

## Purpose
- Implements the DFL FPGA Management Engine platform driver.
- Provides the FME character-device interface, header sysfs, port assign/release ioctls, thermal/power hwmon registration, and subfeature dispatch.

## Important APIs/Data Structures
- `struct dfl_fme` private data stores the FME PR manager platform device and lists of FME regions and bridges.
- `fme_feature_drvs` registers header, PR management, global error, thermal, power, and performance subfeatures.
- `fme_fops` exposes FME open/release/ioctl operations.
- Header sysfs attributes expose port count, bitstream ID/metadata, cache size, fabric version, and socket ID.
- Thermal and power subfeatures register hwmon devices with standard sensor attributes and a few device-specific extras.

## Control Flow
- Probe allocates FME private data, initializes DFL feature drivers, and registers FME file operations.
- Open begins feature-device use and stores feature data in `filp->private_data`; release ends use and clears IRQ triggers when the last user closes.
- Top-level ioctls return API version/check-extension and delegate other commands to subfeature ioctl handlers.
- Header ioctls assign or release ports through the DFL container device.
- Thermal init creates a hwmon device whose visible attributes depend on hardware throttle capability; power init creates a hwmon device with readable alarms and writable thresholds.
- Remove unregisters file ops, uninitializes features, and clears private data.

## Dependencies
- Depends on DFL core APIs, FPGA DFL UAPI, hwmon, perf events through the perf subfeature, MMIO accessors, and FME helper files for PR/error/perf.
- Kconfig requires `FPGA_DFL`, `HWMON`, and `PERF_EVENTS`.

## Integration Points
- Userspace management tools access FME features through `/dev/dfl-fme*`, sysfs, hwmon, and delegated ioctls.
- PR management creates FPGA manager, bridge, and region child devices used by the generic FPGA framework.
- Port assign/release integrates with DFL container-level port ownership and virtualization flows.

## Risks
- Subfeature delegation depends on `-ENODEV` meaning "not handled"; inconsistent subfeature errors can change ioctl behavior.
- Hwmon writes modify power thresholds under the FME lock and must clamp units correctly.
- Last-close IRQ cleanup affects all FME subfeatures and must not race with active users.

## Test/Build Signals
- Build requires `CONFIG_FPGA_DFL_FME`.
- Runtime checks include FME sysfs attributes, FME API version ioctl, port assign/release ioctls, hwmon temperature/power devices, PR ioctl routing, global error sysfs, and perf PMU registration.
