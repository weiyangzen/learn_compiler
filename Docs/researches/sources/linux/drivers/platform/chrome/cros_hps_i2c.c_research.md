# Research: sources/linux/drivers/platform/chrome/cros_hps_i2c.c

## Purpose
This file is a minimal I2C driver for the ChromeOS Human Presence Sensor. It exposes a misc character device named `cros-hps` and uses runtime PM to power the sensor only while userspace keeps the device open.

## Important APIs/Data Structures
`struct hps_drvdata` stores the I2C client, miscdevice, and enable GPIO. The file operations are intentionally small: `hps_open` calls `pm_runtime_resume_and_get`, and `hps_release` calls `pm_runtime_put`. `hps_set_power` drives the enable GPIO.

## Control Flow
Probe allocates driver data, initializes the miscdevice, records client data, obtains the `enable` GPIO as initially high to preserve firmware's power-on state, registers the miscdevice, then powers the sensor off and enables runtime PM. Opening `/dev/cros-hps` resumes the device, which invokes the runtime PM resume callback and sets the GPIO high. Closing the file drops the PM usage count, allowing suspend to set the GPIO low.

Remove disables runtime PM, deregisters the miscdevice, and returns the hardware to its default powered-on state by setting the enable GPIO high.

## Dependencies
The driver depends on I2C core binding, GPIO descriptors, miscdevice support, runtime PM, and ACPI or I2C IDs. It matches ACPI `GOOG0020` and I2C ID `cros-hps`.

## Integration Points
Userspace uses the misc char device as a lifetime handle rather than a data channel. Firmware or board description must provide the enable GPIO. The PM callbacks are declared through `DEFINE_RUNTIME_DEV_PM_OPS`, making the GPIO transition part of runtime PM state changes.

## Risks
There are no read/write/ioctl operations, so any userspace protocol must be implemented elsewhere. Power ownership is tied to open file descriptors; leaked descriptors keep the sensor on. Remove deliberately powers the device back on, which is correct for the documented default but may surprise code expecting removal to leave hardware off.

## Test/Build Signals
Build with I2C, GPIO consumer, miscdevice, PM runtime, and ACPI if using firmware matching. Test miscdevice creation, open/close PM usage counts, GPIO transitions on runtime suspend/resume, probe failure when the GPIO is missing, and remove behavior.
