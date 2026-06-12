# Research: sources/linux/drivers/staging/greybus/vibrator.c

## Purpose
This file implements a Greybus vibrator protocol driver with a simple sysfs timeout control. It turns a remote vibrator on for a requested duration and turns it off through delayed work.

## Important APIs/Data Structures
`struct gb_vibrator_device` stores the Greybus connection, sysfs device, allocated minor, and delayed off work. The sysfs interface is a write-only `timeout` attribute under a custom `vibrator` class. Greybus operation types are `GB_VIBRATOR_TYPE_ON` and `GB_VIBRATOR_TYPE_OFF`.

## Control Flow
Module init registers the class and Greybus driver. Probe validates a single vibrator CPort, allocates state, creates and enables the connection, allocates a minor, creates `vibratorN`, initializes delayed work, and releases runtime PM. Writing a nonzero timeout gets runtime PM, cancels any previous off work, sends ON, and schedules delayed OFF. Writing zero sends OFF immediately. Disconnect cancels pending work, unregisters the sysfs device, disables/destroys the connection, and frees state.

## Dependencies
The driver depends on the Greybus bundle driver model, Greybus operations, runtime PM helpers, Linux device classes, IDA minor allocation, and delayed work.

## Integration Points
It matches `GREYBUS_CLASS_VIBRATOR` as a Greybus bundle driver. Userspace integration is through `/sys/class/vibrator/vibratorN/timeout`.

## Risks
The timeout value is cast to `u16`, so larger sysfs values truncate. `turn_off()` always drops a runtime PM reference, so call ordering must ensure a matching get. The driver uses a custom class instead of an established input/LED/haptics subsystem.

## Test/Build Signals
Build signals are Greybus class-driver and device-class APIs resolving. Runtime signals include class registration, `vibratorN` creation, ON/OFF Greybus operations on timeout writes, delayed shutoff firing, and clean disconnect with pending work canceled.
